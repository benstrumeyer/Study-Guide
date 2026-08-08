Babel. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/babel/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/babel/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/babel/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/babel/high-level-lesson.md)
5. [What Babel Is And Why It Exists](https://github.com/benstrumeyer/Study-Guide/blob/main/babel/lessons/L01-what-babel-is-and-why-it-exists.md)
6. [Running Babel Config And Cli](https://github.com/benstrumeyer/Study-Guide/blob/main/babel/lessons/L02-running-babel-config-and-cli.md)
7. [The Ast And The Three Phase Pipeline](https://github.com/benstrumeyer/Study-Guide/blob/main/babel/lessons/L03-the-ast-and-the-three-phase-pipeline.md)
8. [Presets And Plugins](https://github.com/benstrumeyer/Study-Guide/blob/main/babel/lessons/L04-presets-and-plugins.md)
9. [Preset Env Targets Browserslist](https://github.com/benstrumeyer/Study-Guide/blob/main/babel/lessons/L05-preset-env-targets-browserslist.md)
10. [Polyfills Core Js Usebuiltins](https://github.com/benstrumeyer/Study-Guide/blob/main/babel/lessons/L06-polyfills-core-js-usebuiltins.md)
11. [Jsx And Typescript Transforms](https://github.com/benstrumeyer/Study-Guide/blob/main/babel/lessons/L07-jsx-and-typescript-transforms.md)
12. [Writing A Plugin Visitor Pattern](https://github.com/benstrumeyer/Study-Guide/blob/main/babel/lessons/L08-writing-a-plugin-visitor-pattern.md)
13. [Source Maps And Debugging](https://github.com/benstrumeyer/Study-Guide/blob/main/babel/lessons/L09-source-maps-and-debugging.md)
14. [Babel Vs Swc Esbuild Tsc Toolchain Architecture](https://github.com/benstrumeyer/Study-Guide/blob/main/babel/lessons/L10-babel-vs-swc-esbuild-tsc-toolchain-architecture.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/babel/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/babel/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/babel/dictionary.md)


Part 1. Index.

Babel, JavaScript Compiler.
From "it just works" to "I understand and extend the JS compile pipeline."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: what babel is and why it exists
L02: running babel config and cli
L03: the ast and the three phase pipeline
L04: presets and plugins
L05: preset env targets browserslist
L06: polyfills core js usebuiltins
L07: jsx and typescript transforms
L08: writing a plugin visitor pattern
L09: source maps and debugging
L10: babel vs swc esbuild tsc toolchain architecture


Part 2. Rubric.

Babel, JavaScript Compiler: 1, 10 Self Assessment Rubric.

Babel is one of those tools that most JavaScript developers use every day without fully understanding. If you have never needed to configure it from scratch, debug a broken transform, or explain why a polyfill is missing, you are probably in the 1, 3 range, and that is fine for most application work. The higher rungs are relevant to toolchain authors, library maintainers, and engineers who own the build system for a large team. Be honest: there is no advantage in inflating your score here.

Version specifics (package versions, exact compat data coverage, core js release numbers) change frequently, verify current details in the official Babel and browserslist documentation before relying on them.


Part 3. Concepts.

Babel, JavaScript Compiler: CONCEPTS Ladder.

Babel is one of the most influential tools in the modern JavaScript ecosystem, not because it is flashy, but because it quietly solved a structural problem: the gap between the JavaScript developers want to write and the JavaScript engines can actually run. Understanding Babel from the ground up means understanding how source to source compilation works, how plugin ecosystems are architected, and how toolchain decisions ripple through a codebase's long term maintainability.

Rung 1, Beginner What Babel Is and Why It Exists.

Cluster: The core problem, modern/future JS must run in environments that haven't caught up yet

JavaScript evolves through the TC39 proposal process, but browsers and Node.js ship support for new syntax on their own schedules, and real users sit on older engine versions even longer. Babel is a source to source compiler (transpiler) that reads modern or non standard JavaScript and rewrites it into older, equivalent JavaScript that wider environments can execute. The critical distinction to internalize early is between syntax (new grammar constructs like arrow functions, optional chaining, or class fields, things the parser must understand) and built ins (new runtime globals and prototype methods like Promise, Array.prototype.flat, globalThis, things the engine must supply). Babel transforms the former; for the latter you need polyfills, which are a separate concern. Babel sits early in the typical toolchain: your editor produces source, Babel compiles it, a bundler packages the output, and the browser or Node.js runs it.

Handle: Take a small file using an arrow function, const, and a template literal. Run it through the Babel REPL and then via the locally. Read the ES5 output line by line: note that const becomes var, the arrow function becomes a named function expression that captures this differently, and the template literal becomes string concatenation. Explain why each change is necessary, what older engine behavior each rewrite sidesteps.

Rung 2, Beginner Running Babel: CLI, Config Files, and the Build Loop.

Cluster: Practical setup and the config resolution model

Getting Babel running requires understanding three packages and their distinct roles: is the engine (no transforms on its own), is the command line runner, and presets/plugins are what actually do the transforming. Config file choice matters more than it seems: babel.config.json (or /) is project wide and always resolved from the project root, it applies to files inside node modules too if you ask Babel to compile them, which makes it the right choice for monorepos and application level configs. / is file relative and only applies to files within the package it lives in, making it the right choice for per package overrides in a monorepo. Both formats accept the same keys: presets, plugins, and overrides. Running Babel from the CLI compiles files you point it at; in a real project, a bundler (webpack via, Rollup/Vite via or equivalent) invokes programmatically on each module as it is encountered. Babel itself only transforms; it does not resolve modules, split chunks, or watch files, that orchestration belongs to the tool above it.

Handle: Stand up a minimal project with package.json, a babel.config.json specifying one preset, and an npm script that compiles to via. Then add a nested subdirectory with its own that adds an extra plugin. Show that the nested config only activates for files inside that directory, demonstrating the resolution boundary difference between the two config types.

Rung 3, Novice The AST and the Three Phase Pipeline.

Cluster: Parse becomes Transform becomes Generate, why trees beat text manipulation

Every Babel transform operates on an Abstract Syntax Tree, not on raw source text. The pipeline has three distinct phases: (formerly Babylon) reads source text and produces an AST following Babel's ESTree derived node spec; walks that tree and invokes visitor handlers; serializes the (possibly mutated) tree back into source code. An AST node is a plain JavaScript object with a type string (e.g., ), location metadata (start, end, loc), and child node references. The reason Babel works on a tree rather than text is correctness: a regex that "finds arrow functions" will misfire on strings, comments, and nested contexts, while a tree transform operates on the actual syntactic structure. is the vocabulary library, it provides type check predicates  and builder functions  for creating and testing nodes safely. Tokens are the raw lexer output (punctuation, keywords, literals); nodes are the structured tree constructed from tokens, you almost never touch tokens when writing transforms.

Handle: Paste several code snippets into astexplorer.net with the Babel parser selected. For each, identify the VariableDeclaration, ArrowFunctionExpression, Identifier, and CallExpression nodes and trace how a single source construct maps to a subtree. Then write a small script that calls directly and prints the type of every top level statement in a source file, so you've held the AST in your hands in code rather than just in the browser tool.

Rung 4, Novice Presets and Plugins: How Transforms Are Packaged.

Cluster: The unit of transformation and the ordering rules that trip people up

A plugin is the atomic unit of transformation: it tells Babel's traversal what AST node types to visit and what to do when it finds them. A preset is a curated, ordered collection of plugins (and possibly nested presets) bundled for distribution. The ordering rules are the first real gotcha: plugins run before presets; within plugins, they run first to last; within presets, they run last to first (reverse order). This asymmetry exists so preset authors can safely compose presets without trampling each other, but it bites anyone who assumes natural order. There are two kinds of plugins: syntax plugins, which only enable the parser to accept new grammar without transforming it (useful when another tool will handle the rewrite), and transform plugins, which do the actual AST mutation and usually enable their matching syntax plugin automatically so you don't double declare. Options pass to a plugin or preset via the two element tuple form. The composability guarantee is that each plugin's visitor operates locally on the nodes it touches, leaving the rest of the tree alone.

Handle: Write a Babel config that uses two transform plugins plus one preset where ordering matters, for example, arrange two plugins so one must see the output of the other to behave correctly. Run the same source through both orderings, capture the diff in generated output, and document exactly which ordering rule (plugin before preset, or first to last within plugins) explains the difference you observed.

Rung 5, Intermediate @babel/preset env, Targets, and Browserslist.

Cluster: Compile only what your targets actually need

Before, developers hand picked transforms, a tedious, error prone process. inverts the model: declare your target environments and the preset consults a compatibility data table (built from data like MDN and caniuse) to include only the transforms those targets actually lack. Targets can be specified directly via the targets option in your Babel config, via a browserslist query string, or via a file or browserslist field in package.json, with a defined precedence order between them (verify current docs for the exact priority). The practical effect is that compiling for a modern query produces substantially less output than compiling for a legacy query including old browsers, because transforms for long supported syntax are simply omitted. You can target Node.js versions directly, and the target shortcut compiles to the minimal set needed for environments that support ES modules natively. Setting targets too loosely (e.g., ) pulls in transforms you don't need and bloats your output; setting them too tightly risks shipping code that breaks real users.

Handle: Configure twice, once with a modern browserslist query, once with a legacy one that includes old browser versions. Run the same source file through both configs and diff the output: note which transform plugins appear in the legacy build that are absent from the modern build. Cross check your query resolution using the browserslist CLI  to see exactly which browser/version pairs each query resolves to.

Rung 6, Intermediate Polyfills: core js, useBuiltIns, and the Syntax/Runtime Split.

Cluster: Syntax transforms and runtime polyfills are different problems, know which tool to reach for

Transpiling syntax is only half the gap closing story. New built in globals (Promise, Map, WeakRef) and new prototype methods (Array.prototype.flat, Object.fromEntries) don't exist in older engines, and Babel's syntax transforms cannot conjure them, they need runtime polyfill implementations injected at startup. integrates with (a comprehensive polyfill library) to do this injection. The useBuiltIns option has three modes: false means no polyfill injection; means replace a single top level with only the subset your targets need (a one time import replaces the blanket import); means automatically inject per file only the polyfills that file's code actually references, with no manual import required. You must pin a corejs version in your config to match the installed package, mismatches cause silent injection gaps. The global pollution problem is why these two modes are fine for apps but wrong for libraries: classic polyfills patch global prototypes, which will silently affect every consumer of a published library. The library answer is with, which aliases helpers and built ins to local imports rather than global patches, keeping your library's polyfill footprint entirely contained.

Handle: Take one source file that uses Promise and Array.prototype.includes. Produce three builds: one with, one with, and one using. Diff the import statements in each output and write a short paragraph explaining which you would pick for a shipped application versus a published npm library, anchored in the global pollution argument.

Rung 7, Advanced JSX and TypeScript Transforms.

Cluster: Babel as a syntax stripper for non standard dialects, and what it deliberately does not do

Babel's reach extends to syntax that is not standard JavaScript at all. handles JSX: it rewrites JSX elements into function calls. The "classic" runtime compiles to, requiring React in scope; the "automatic" runtime (introduced to reduce boilerplate) auto imports the jsx helper from so you no longer need at the top of every file. Preset react also supports development mode additions like source and self annotations for better error messages. handles TypeScript by stripping type annotations, and this is the key thing to understand and never forget: Babel performs type erasure, not type checking. It has no type information, performs no inference, and will happily compile a file with type errors into runnable JavaScript. A separate step (or your editor's language server) is still required for type safety. This type erasure only approach has limits: certain TypeScript features that require type information to lower correctly, inlining, legacy namespace/module constructs, some decorator forms, are either unsupported or require workarounds. The tradeoff developers accept is speed and a single compile pipeline in exchange for moving type checking to a parallel process.

Handle: Configure a project to compile files through and (automatic runtime). Demonstrate two things in the output: that JSX becomes runtime calls with no React.createElement, and that a deliberate type error (e.g., assigning a string to a number typed variable) compiles cleanly through Babel, then show flagging the same error. This concretely proves Babel's role is transformation, not type safety.

Rung 8, Advanced Writing a Plugin: The Visitor Pattern.

Cluster: The path abstraction, node builders, and the discipline of a safe, idempotent transform

To write a Babel plugin you export a function that returns an object with a visitor. The visitor's keys are AST node type strings (e.g., ) and the values are handler functions that Babel calls whenever it encounters a matching node during traversal. The handler receives a path, not just the node. The path is the richer object: it carries the node itself, links to parent and sibling paths, scope information (what identifiers are in scope and where they are bound), and mutation methods like, and. provides validated builder functions  and type predicates, always use builders rather than constructing raw objects, because builders enforce required fields and produce valid nodes. Handlers run on enter by default (before children are visited); an exit handler runs after all children have been transformed, which matters when your transform must see a subtree in its final state. When doing identifier renaming or introducing new bindings, use scope methods  to avoid collisions. The main discipline hazard is infinite loops: if your visitor replaces a node with another node of the same type it visits, Babel will visit that replacement and loop, guard against this by marking replaced nodes or checking their shape before re entering.

Handle: Write a plugin that removes calls (any method on console) from production builds. Use predicates to identify the call shape, to eliminate it, and test it with 's transformSync against input/output fixture strings in a small test file, so you have verified, runnable evidence that the transform works rather than a hand waved demo.

Rung 9, Expert Source Maps and Debugging Transformed Code.

Cluster: Keeping generated code debuggable, the source map spec, Babel's emission, and chain composition

Compiled code is opaque without source maps. A source map is a JSON file  that encodes a mapping from byte positions in the generated output back to positions in the original source. The core of the format is a mappings field, a compact VLQ (variable length quantity) encoded string of (generated column, source file index, original line, original column, names index) tuples, along with a sources array, an optional sourcesContent array (embedding the original source text inline), and a names array for identifier mappings. Babel emits source maps when you set the sourceMaps option to true (produces a separate file), (base64 encodes the map into the file as a comment), or. A plugin that constructs new AST nodes without preserving or setting loc/start/end metadata introduces gaps in the map, breakpoints start landing on the wrong line. In a real toolchain, maps compose across stages: Babel emits a map, the bundler consumes it and emits a composed map, a minifier does the same, and the final map still (if everything is correct) points breakpoints back to your original source. Debugging bad maps means examining the raw mappings field (tools like help), checking that each transform stage is consuming and re emitting maps, and confirming the comment in each output file points to the right place. There is also a production tradeoff: shipping source maps alongside your bundle exposes your original source to anyone who fetches them, many teams serve maps to their error monitoring tool privately and exclude them from the public CDN.

Handle: Build a project with. Load the output in browser devtools or Node.js with source map support enabled, set a breakpoint, and confirm it lands on the correct line in original source. Then modify a plugin (or write a small stub) that builds a replacement node without copying loc from the original, rebuild, and show the breakpoint drifting, explaining the drift in terms of which mappings entries are now missing or zeroed.

Rung 10, Master Babel vs swc/esbuild/tsc: Toolchain Architecture Decisions.

Cluster: Choosing and composing compilers at an architect level, speed, ecosystem, type checking, and customizability as axes

At senior/architect level the question is not "how does Babel work" but "which compiler(s) should this codebase use, and for what jobs." Babel's enduring strengths are its plugin ecosystem (decades of community plugins, codemods, and macros with no equivalent elsewhere), its authoring API (you can do AST level transforms that swc and esbuild simply don't expose), and its mature handling of edge cases across proposal stages. Its weakness is performance: it is written in JavaScript and is substantially slower than native compiled alternatives. swc (Rust) and esbuild (Go) win on raw throughput by a large margin, dev server startup and hot reload feel different at scale, but their plugin stories are narrower or in earlier states (verify current docs for each tool's current plugin API surface and stability). tsc is in a different category entirely: its job is type checking and declaration file emission, not fast transpilation. It is the only tool in this set that actually knows your types. A common real world composition is: esbuild or swc for fast transpilation in dev and production builds, in CI for type safety, and Babel retained only where a specific plugin or macro (a custom lint rule, a test instrumentation transform, a legacy codemod) has no swc/esbuild equivalent. Migration risk lives in behavioral parity gaps: decorator semantics (especially legacy vs. the newer TC39 proposal), inlining, TypeScript namespace constructs, and any Babel specific plugin that rewrites application code, these all need explicit verification before you can declare a migration safe. The decision framework is: pick tools by the job they are best at, not by tribal preference, and be explicit about which tool is authoritative for each concern.

Handle: Write an Architecture Decision Record (ADR) for a realistic TypeScript + React codebase. For each of the four axes, speed, ecosystem/plugin needs, type checking, and customizability, state which tool(s) you assign that job to and why. Name any specific Babel plugins the project currently uses that would block a clean migration to swc or esbuild, and state what you would verify (functionally, not with specific benchmark numbers, check current docs for those) before committing to the switch. The ADR should be a document a new team member could read to understand not just what was decided but why the axes matter.


Part 4. High Level Lesson.

Babel: The JavaScript Compiler, Ground Up to Architect Level.

Babel is a source to source compiler (a "transpiler"): it reads JavaScript (or JSX, or TypeScript) and writes JavaScript, an older, more widely supported dialect. It exists because the ECMAScript spec adds syntax faster than browsers and Node versions actually deployed in the world catch up to it. Babel is the quiet infrastructure underneath nearly every modern JS build, and understanding it deeply means understanding source to source compilation, plugin ecosystem architecture, and how toolchain choices ripple through a codebase's long term health.

By the end of Level 10 you will be able to: explain precisely what Babel does and does not do; configure it from scratch for real projects, monorepos, and libraries; read and manipulate its AST directly; author your own plugins with the visitor pattern; reason about polyfills and bundle size; wire up JSX/TypeScript pipelines correctly; keep source maps intact through a multi tool build chain; and make (and defend) an architect level decision about when Babel, swc, esbuild, or tsc is the right tool for a given job.

How to use this lesson.

Each level builds strictly on the ones before it, Level 3 (the AST) is the hinge the whole rest of the guide swings on, so don't skip it even if you already "know" Babel from configuring presets by copy paste. Read levels in order the first time; afterward, use it as a reference and jump to whichever level matches the bug or decision in front of you. Talk through the "Prove it" line at the end of each level out loud, that's the hands on check that you actually absorbed the concept, not just recognized the words.

The 10 Level Map.

Level 1, What Babel Is and Why It Exists.

Capability: You understand the core problem Babel solves and can place it in a toolchain.

Cluster: The core problem, modern/future JS must run in environments that haven't caught up yet.

Teaching.

JavaScript evolves through the TC39 proposal process, adding new syntax roughly once a year. But browsers and Node.js ship support for that syntax on their own schedule, and real users sit on old engine versions even longer, corporate lockdowns, embedded devices, slow upgrade cycles. The gap between "what the spec allows" and "what deployed engines support" can be years wide. Babel exists to let you write today's JavaScript and ship code that runs across that entire span of engines.

Babel is a source to source compiler, also called a transpiler: a compiler whose output is a different dialect of the same language rather than a lower level language (contrast a C compiler, which outputs machine code). Input is JavaScript text; output is JavaScript text. Babel is not a bundler, it does not combine files or resolve import paths across a module graph. It is not a type checker. It is a syntax rewriter, full stop. Hold that mental model; everything else, presets, plugins, polyfills, source maps, is detail layered on top of it.

The single most important distinction in this entire guide, introduced right here at Level 1: syntax vs. built ins.

Syntax is grammar, the set of token sequences the parser accepts: arrow functions, const/let, template literals, optional chaining, nullish coalescing, destructuring, spread, class fields, async/await. If the engine's parser doesn't recognize the grammar, it throws a SyntaxError before running a single line. Babel's job is to rewrite this into equivalent older grammar. When it rewrites an arrow function to a regular function expression, it isn't just swapping keywords, arrow functions capture this lexically from the enclosing scope, while regular functions get a new this per call. Babel must preserve that semantic, typically by introducing a in the outer scope and rewriting references inside the function body to this.

Built ins (runtime APIs / features) are objects and methods that must already exist in the global environment at runtime: Promise, Map, Set, Symbol, Array.prototype.includes, Object.assign, fetch, globalThis. These are not grammar, the parser accepts fine even on an ancient engine, but if the built in isn't actually implemented, you get a ReferenceError or TypeError at runtime, not a syntax error at parse time.

Babel transforms syntax. It does not supply built ins. This is where beginners burn hours: code compiles cleanly, ships, and then crashes in an old browser because Array.prototype.includes doesn't exist there. That's not a Babel bug, Babel correctly left that expression alone because it's syntactically valid in any JS version. Supplying missing built ins is a polyfill's job (core js, wired in via 's useBuiltIns option, the whole subject of Level 6).

Babel sits early in a typical build pipeline: your source (//) becomes Babel (rewrites syntax, strips types, transforms JSX) becomes a bundler (webpack, Rollup, esbuild, Vite, resolves imports, splits chunks, tree shakes) becomes the browser or Node.js executes the result. Babel almost always runs before the bundler, often invoked by the bundler via a loader/plugin ( for webpack, for Rollup). Babel only ever sees and transforms one file at a time; it never resolves cross file imports, that orchestration belongs to whatever sits above it.

Prove it: Take a small file with an arrow function, const, and a template literal. Run it through the Babel REPL, then via locally, targeting ES5. Read the output line by line and explain each change: why const becomes var, why the arrow function becomes a named function expression (and how this capture is preserved when relevant), why the template literal becomes string concatenation, and confirm that a call like passes through completely untouched, because that's a built in, not syntax.

Level 2, Running Babel: CLI, Config Files, and the Build Loop.

Capability: You can set up Babel from scratch and reason correctly about which config file applies where.

Cluster: Practical setup and the config resolution model.

Teaching.

A working Babel setup requires understanding three moving parts and their distinct roles. is the engine, it implements the parse/transform/generate pipeline and exposes the programmatic API (transformSync, transformAsync, transformFile). It does nothing on its own; zero transforms without plugins or presets. is a thin wrapper that gives you the babel terminal command, it walks a directory, hands each file to, and writes output to a destination directory (mirroring the source tree). Presets and plugins (Level 4) are what actually rewrite code.

Config file choice matters more than it looks like it should, and it's the most common source of "why isn't my config applying" confusion.

babel.config.json (or //) is project wide. Babel expects it at the project root (next to package.json) and does not walk up looking for it, it applies to every file Babel compiles in the project, including files inside node modules if you explicitly ask Babel to compile them. This is the right default for monorepos, application level configs, and anything a tool like Jest needs to apply outside the normal source tree.

/ is file relative. When Babel compiles a file, it walks up the directory tree from that file looking for a, and stops the moment it hits a package boundary, any directory containing a package.json. Its scope is only the package it lives in; a in never touches. This is the right choice for per package overrides in a monorepo, or for library authors who want config isolated from whatever app consumes them.

Both formats accept the same keys, presets, plugins, overrides, and (for variants only) dynamic logic keyed off things like process.env.NODE ENV. Static configs cannot contain logic. Both presets and plugins accept options via the tuple form: instead of a bare string, a two element array, this is the only way to pass options to an individual plugin/preset; putting options as a sibling key elsewhere in the config is silently ignored.

Running Babel via the CLI compiles files you point it at directly, mirroring the directory structure into. In a real project, a bundler more commonly invokes programmatically per module as it resolves the dependency graph ( for webpack, equivalent plugins for Rollup/Vite). Either way, Babel reads the same config file, babel.config.json at the root, so your config is a single source of truth across your CLI build script, your dev server bundler, and your test runner's transform step. Babel itself never resolves modules, splits chunks, or watches files unassisted, a bare flag recompiles changed/added files but does not clean up files deleted from source, and does not follow import statements to compile files outside what you pointed it at.

An overrides array inside babel.config.json lets you apply config conditionally by path pattern entirely within the root config, sidestepping 's file relative resolution model when you want a single canonical file.

Prove it: Stand up a minimal project, package.json, a babel.config.json with one preset, and an npm script compiling to via. Add a nested subdirectory with its own adding an extra plugin/override. Rebuild, and show that the nested config's effect appears only in files under that subdirectory, demonstrating the resolution boundary difference between project wide and file relative config.

Level 3, The AST and the Three Phase Pipeline.

Capability: You understand parse becomes transform becomes generate and can read/build AST nodes.

Cluster: Parse becomes Transform becomes Generate, why trees beat text manipulation.

Teaching.

Every Babel transform operates on an Abstract Syntax Tree, never on raw source text. Why not just use regex on the text? Because a regex that "finds arrow functions" will misfire the moment an arrow function looking string appears inside a string literal, a comment, or some nested syntactic context it wasn't built to distinguish, string manipulation has no concept of meaning, only characters. A tree, by contrast, represents the grammatical structure, each node corresponds to exactly one syntactic construct, so a transform can operate with surgical precision on only the right kind of node, wherever it appears.

The pipeline has three distinct phases, each owned by a separate package:

Phase 1, Parse (, formerly Babylon). A hand written recursive descent parser (not tool generated, which is what gives it the flexibility to handle JSX, TypeScript, decorators, and not yet standard proposals). Internally it works in two sub steps: tokenization/lexing breaks raw characters into a flat sequence of tokens (keywords, identifiers, punctuators, literals, no structure, just a list), then parsing consumes that token stream and builds nested node objects according to grammar rules, producing a tree rooted at a File node (with ast.program.body holding the actual statements, a very common beginner mistake is reading ast.body instead of ast.program.body). Every node has a type string (e.g. ), location metadata (start, end, loc with line/column), and node specific child fields. The Babel AST is a superset of the ESTree spec (the community standard AST shape also used by ESLint/Acorn), extended for JSX, Flow, TypeScript, and newer proposals. You almost never touch tokens directly, the tree is the interface you work with.

Phase 2, Transform. Walks the AST depth first and invokes handler functions registered in a visitor object whose keys are node type names. This is the visitor pattern: your code sits still, declaring interest in certain node types; the traverser moves the tree past your handlers and calls them when it finds a match. Crucially, the argument passed to your handler is not the raw node, it's a Path, a richer wrapper carrying the node itself, links to the parent node/path, scope information (what identifiers are bound where), and mutation methods (, ). Scope awareness is what makes tree transforms categorically safer than regex: to rewrite an arrow function correctly, you need to know whether this was captured from an outer scope, path.scope gives you exactly that, with zero equivalent in a text based approach.

Phase 3, Generate. Serializes the (possibly mutated) tree back into source text, printing each node type per its formatting rules, and optionally emits a source map, a record of which output character ranges came from which input character ranges (the whole subject of Level 9). If a plugin introduces new nodes without preserving loc/start/end metadata, the generator has nothing to map those positions to, a silent gap that later confuses anyone debugging the transformed output.

is the vocabulary library threading through all of this: it exports builder factory functions for every node type  that validate their arguments and produce correctly shaped nodes, plus type guard predicates (, with an optional second argument for shape matching) for safely checking node shapes inside a visitor. Always prefer builders over hand assembling plain objects, a builder enforces required fields; a malformed hand built node crashes unpredictably at code generation time.

Prove it: Paste several snippets into astexplorer.net (Babel parser selected) and identify the VariableDeclaration, ArrowFunctionExpression, Identifier, and CallExpression nodes for each, tracing how one source construct maps to a subtree (note especially that an arrow function's body can be either a BlockStatement, if curly braced, or a bare expression node otherwise, a common source of fragile visitor code). Then write a script that calls directly (with if the file uses import/export) and prints the type of every top level statement, so you've held a real AST in code, not just in a browser tool.

Level 4, Presets and Plugins: How Transforms Are Packaged.

Capability: You understand the plugin/preset model and its ordering rules well enough to diagnose ordering bugs.

Cluster: The unit of transformation and the ordering rules that trip people up.

Teaching.

A plugin is the atomic unit of transformation: a factory function returning an object with a visitor, Babel calls the corresponding handler whenever traversal hits a matching node type. A preset is a curated, ordered collection of plugins (and possibly nested presets) bundled for shareable distribution. Under the hood a preset is just plugins; you can always expand one into its constituent list and reason about it step by step. Presets aren't a black box, just a convenience.

There are two families of plugin. Syntax plugins (naming convention ) only teach the parser to accept new grammar, they enable, they don't rewrite. You'd reach for one when you want to parse a construct without transforming it (e.g., a linter that needs to read decorator syntax but shouldn't rewrite it). Transform plugins (, or for lower stage proposals, naming conventions have shifted over Babel's history, verify current docs) actually mutate the AST, and they almost always auto enable their matching syntax plugin internally, so you never need to declare both.

Now the ordering rules, memorize these, because nearly every "why did my output change unexpectedly" debugging session starts here:
Plugins run before presets, full stop, regardless of where each is declared in the config.
Within plugins, they run first to last, index 0, then 1, then 2, exactly as written.
Within presets, they run last to first (reversed!). This surprises everyone the first time. The historical reason: the convention became "more specific goes last" (e.g. at index 0, a framework preset at index 1); reversing iteration means the more specific preset runs first, producing output the general preset can then process. Practical mnemonic: "later in the array = earlier to execute" for presets.

Written out: becomes A, then B, then C. becomes Z, then Y, then X. Full order when both exist.

Why does order matter concretely? Because plugins communicate only through the shared AST shape they produce and consume, this is what makes the system composable (a plugin doesn't need to know anything about other plugins, only about the node types it touches) but it also means a plugin that depends on another plugin's output must be ordered after it. The canonical example: class properties must run before the class to function transform, because the class to function transform needs to see the constructor in order to hoist field initializer assignments into it; running them in the wrong order silently drops or misplaces the field initialization. (There is one escape hatch to the "plugins only communicate via the AST" rule: plugins sharing a single Babel invocation, a plugin pass, can also communicate through a shared state object passed to visitor handlers; useful, but an advanced pattern covered properly at Level 8.)

Options are always passed via the tuple form, this is the only correct way; a config key placed elsewhere is silently ignored, which is a very common early mistake.

Prove it: Write a config using two transform plugins plus one preset where ordering matters, e.g. before versus the reverse. Run identical source through both orderings, diff the output, and write down exactly which ordering rule (plugin before preset, or first to last within plugins) explains the observed difference.

Level 5, @babel/preset env, Targets, and Browserslist.

Capability: You can configure correctly for a real project and diagnose bundle bloat from loose targets.

Cluster: Compile only what your targets actually need.

Teaching.

Before existed, developers hand picked individual transform plugins, tedious and error prone, and it usually erred toward "compile everything down to ES5 always," even for modern Chrome that needed none of it. inverts the model entirely: you declare your target environments, and the preset consults a compatibility data table, generated from sources like MDN and caniuse, to determine which JS features your targets already support natively, and includes only the transforms for the features they lack. The algorithm: resolve targets to concrete environment versions becomes look up each feature in compat data becomes if every environment in your target set natively supports a feature, skip its transform; if any environment lacks it, include the transform. The weakest link in your target set determines what gets compiled, target Chrome 121 and IE 11 together, and IE 11's gaps mean arrow functions get transformed even though Chrome never needed it.

Targets can be declared in several places, with a strict precedence order: (1) the targets option inside itself, highest precedence; (2) a top level targets key in babel.config.json (Babel 7.13+), which picks up automatically; (3) a file at the project root; (4) a browserslist key in package.json. Critically: if targets is set via (1) or (2), Babel does not consult the browserslist files at all, it uses the explicit value directly. This can cause silent drift: if you have both a (which other tools like Autoprefixer/ESLint also read) and an explicit targets in Babel config, Babel and those other tools may target different environments without any error. (Exact precedence details change over time, verify current docs.) The practical recommendation for most projects: pick one canonical declaration, usually or package.json's browserslist field, so every tool in your stack shares the same target set, and don't also set an explicit targets in Babel config unless you deliberately want to diverge.

A browserslist query is a declarative filter over real world browser usage data (sourced from caniuse.com), composed of usage based selectors, recency based, named (, ), and status based (, excludes browsers with no updates in 24 months). Queries combine with implicit AND across lines and explicit not negation. Always verify what a query actually resolves to, run and read the concrete version list; in particular resolves to the last 2 releases of every tracked browser, including obscure ones you probably didn't intend to support, and the resolved set drifts over time as browsers update.

You can target Node directly via (the Node version running the Babel process right now, great for test runners like Jest that execute in the same environment they build for, but dangerous in production configs where the build machine's Node version may differ from the deployment target, pin an explicit version like there instead) or / for a pinned version. The shortcut targets browsers with native ES module support, since module capable browsers also support nearly all ES2015+ syntax, this compiles to a minimal transform set, and is the entry point to differential serving (shipping a modern bundle plus a legacy fallback bundle, serving the right one per client).

Directional intuition to internalize: looser targets becomes more transforms becomes bigger, slower output, broader compatibility. Tighter targets becomes fewer transforms becomes smaller output, narrower compatibility. Including a single old target like IE 11 can force async/await into a regenerator based state machine (requiring the separate library), balloon destructuring/spread into helper function calls, and roughly double or triple output size compared to a modern only target, a cost every modern browser user pays even though they don't need any of it. Also remember: targets control syntax transforms only, never polyfills, even a perfectly targeted build will still throw a TypeError calling in an environment that lacks it, because that's a built in gap, not a syntax gap (Level 6 territory). And when a bundler is downstream, set so ES module syntax passes through untouched, letting convert import/export to CommonJS first would break the bundler's ability to tree shake.

Prove it: Configure twice against the same source file, once with a modern browserslist query, once with a legacy one including old browsers. Diff the output and note which transform plugins fire in the legacy build but not the modern one. Cross check both queries with to see exactly which concrete browser/version pairs each resolves to.

Level 6, Polyfills: core js, useBuiltIns, and the Syntax/Runtime Split.

Capability: You can reason about polyfill injection end to end and choose the right strategy for apps vs. libraries.

Cluster: Syntax transforms and runtime polyfills are different problems, know which tool to reach for.

Teaching.

Transpiling syntax is only half the gap closing story. New built in globals (Promise, Map, WeakRef) and new prototype methods (Array.prototype.flat, Object.fromEntries) simply don't exist in older engines, and no amount of syntax rewriting conjures them into existence, they need actual runtime implementations injected before your code runs. core js is the comprehensive polyfill library that provides those implementations (v3 is the modern standard; covers essentially the whole ECMAScript spec through recent proposals). Babel doesn't write polyfills itself, it figures out which core js modules your targets need and injects the right import/require statements. Think of it as: Babel is the electrician, core js is the plumbing; rewiring outlets to the right shape doesn't install water lines.

You must pin a corejs version in your Babel config (, or more precisely ) to match the actually installed package version, a mismatch causes either wrong import paths or missing polyfills, sometimes silently.

's useBuiltIns option controls injection strategy, with three modes:

false (the default), Babel injects nothing. Correct only if you're handling polyfills entirely outside Babel (a CDN bundle, a deliberate decision not to need them), or you're a library deferring this to instead., you write exactly one at your application's entry point, and Babel replaces that single line with individual imports for every polyfill module your declared targets are missing, regardless of whether your own code actually uses each one. This gives complete, predictable coverage (including third party dependency needs you might not be aware your own code triggers) at the cost of potentially importing polyfills nothing in your bundle calls., Babel statically analyzes each file as it compiles it and auto injects only the polyfills that file's code actually references, no manual import required. This produces the smallest bundles, but it's a best effort static analysis of your own source files, it does not see into node modules by default, so if a third party dependency internally calls and your own code never mentions it, usage mode won't polyfill it for that dependency, and you'll get a runtime crash traceable to a package you didn't audit. (Mitigation: include node modules in Babel's transform scope, at a real build time cost, or switch to for guaranteed coverage.)

The global pollution problem is the reason this whole picture bifurcates between apps and libraries. Every strategy above works by monkey patching, literally assigning onto Array.prototype, globalThis.Promise, etc. For an application you fully own end to end, that's fine; there's no one above you to conflict with. For a published library, it's a real hazard: your polyfill might silently override a different implementation the consuming app deliberately chose (whichever loads last wins, invisibly), consumers get global side effects they never consented to just from importing your package, and duplicate patching across dependencies can't be deduplicated by a bundler. The npm ecosystem norm is unambiguous: published libraries must not patch globals.

The library answer is paired with. This plugin solves two problems at once. First, Babel normally inlines small helper functions ( classCallCheck, asyncToGenerator, objectSpread) into every file that needs them, instead rewrites those into a shared, cutting duplication across a large project. Second, the polyfill fix, when configured with, it rewrites usages of built ins into local imports from rather than global patches: becomes something like. The global Promise is never touched; your consumer's environment stays untouched. Note and are runtime dependencies (not devDependencies), they must ship alongside your published package because the compiled code imports from them at execution time.

One more gap to remember: core js covers only the ECMAScript specification, language built ins. It does not cover Web APIs like fetch, IntersectionObserver, or ResizeObserver, which live outside the JS spec proper and require separate polyfill packages (, etc.). Don't expect core js to make fetch work in IE 11.

Prove it: Take one source file using Promise and Array.prototype.includes. Produce three builds, and one using with, and diff the import statements each produces. Write a short paragraph on which you'd pick for a shipped application versus a published npm library, anchored specifically in the global pollution argument.

Level 7, JSX and TypeScript Transforms.

Capability: You can configure and troubleshoot JSX and TypeScript transforms, and you understand exactly where Babel's responsibility ends.

Cluster: Babel as a syntax stripper for non standard dialects, and what it deliberately does not do.

Teaching.

Babel's reach extends past standard JavaScript entirely, into syntax that no JS engine could ever parse on its own.

JSX  is not valid JavaScript. When Babel's parser (with the JSX parser plugin active) hits it, it produces a JSXElement node, a JSX specific subtree with an openingElement, children, and closingElement. then rewrites every JSXElement into a plain CallExpression. Two modes exist. Classic runtime (historical default) compiles to, which is exactly why, pre React 17, every file using JSX needed at the top even if nothing in the file visibly referenced React: the compiled output referenced it. Automatic runtime (current default, React 17+) instead auto inserts and compiles to, no manual React import required anywhere, ever, purely for the JSX transform's sake. Fragments  compile to React.Fragment calls under classic or the Fragment export under automatic. A option (typically keyed off NODE ENV) adds source/ self props carrying file/line metadata, which is what powers React DevTools' "click to open in editor" and sharper error overlays.

TypeScript is handled by, and the concept to internalize permanently is: Babel performs type erasure, not type checking. It strips everything TypeScript only, variable/parameter/return type annotations, interface/type declarations, type only imports/exports, generic type parameters on calls, type assertions (as, angle bracket casts), non null assertions, access modifiers (private/protected/readonly, the member stays, the keyword vanishes), leaving valid JavaScript behind, with zero inference, zero validation, zero awareness of whether your code is actually type correct. A file with a glaring type error compiles through Babel cleanly and runs. This isn't a bug; it's the deliberate tradeoff that gives Babel's TypeScript handling its speed, no whole project type graph to build, just per file syntax stripping. A separate pass (or your editor's language server) is still required for actual type safety; skipping it means your "TypeScript" project has no enforcement mechanism at all, just decoration.

Because Babel compiles files strictly one at a time with zero cross file context, certain TypeScript features that fundamentally require multi file type information cannot be safely lowered: (TypeScript's compiler normally inlines each member's literal value at every usage site across the whole project; Babel, seeing only one file, cannot do this, by default it treats like a regular runtime enum, which can produce a ReferenceError if the enum's declaration lives in a file Babel didn't happen to also compile in the same pass), legacy namespace/module constructs with runtime content that merge across files, and some decorator forms (TypeScript's legacy decorator spec and the newer TC39 stage 3 spec are genuinely different, incompatible implementations, and mixing the wrong plugin version against the wrong tsconfig setting produces decorators that silently misbehave at runtime rather than erroring). TypeScript's own compiler flag exists precisely to make this constraint visible: it makes tsc itself error on any pattern that would be unsafe to compile file by file (the most common trip: re exporting a type without the type keyword, where Foo is a type needs to be instead). Always enable isolatedModules when Babel, not tsc, owns emit.

Preset ordering matters here concretely, tying directly back to Level 4's reversal rule: with, runs first (last in the array), stripping types before ever sees the file, before finally downlevels the resulting plain JS. Reverse that order and the JSX transform would choke trying to parse leftover TypeScript generics as if they were JSX attributes.

Prove it: Configure a project compiling through + (automatic runtime). Demonstrate two things concretely: that JSX becomes bare / runtime calls with no React.createElement anywhere in the output, and that a deliberately wrong type assignment (a string where a number typed field is expected) compiles cleanly through Babel, then show flagging that exact error. This is the whole lesson made concrete: Babel transforms, tsc checks; they are not substitutes for each other.

Level 8, Writing a Plugin: The Visitor Pattern.

Capability: You can author a Babel plugin from scratch, safely and idempotently.

Cluster: The path abstraction, node builders, and the discipline of a safe transform.

Teaching.

A Babel plugin exports a function receiving the API object (conventionally destructured as ) and returning an object with a visitor, keys are AST node type strings, values are handler functions Babel calls whenever traversal encounters a matching node. This is a design pattern (the "visitor pattern"): your logic sits still, keyed by type; the traverser walks the data structure past it and dispatches.

The single most important discipline: you receive a Path, never operate on the raw node directly. A NodePath wraps the node with its full traversal context, path.node (raw node), path.parent/path.parentPath, path.scope (the lexical scope model), and the mutation API, /, (don't descend into this node's children), (halt traversal entirely), (get a child path), and type guard shortcuts like. Never do or otherwise hand mutate node fields, this bypasses Babel's internal bookkeeping (the traversal stack, scope bindings, generator hints all silently go stale), producing corruption or a crash at code generation time rather than a clear error where you made the mistake.

Every node type can be visited via enter (default when you write a bare function, fires before descending into children) or explicitly via (fires after all children have already been visited). This choice matters concretely: if your transform replaces a node with a new subtree containing children that would themselves match your visitor's own keys, handling in enter re enters the traverser into your freshly created nodes, a genuine infinite loop hazard. Handling in exit sidesteps this because by then children have already been processed by this pass; alternatively, call right after a replacement to explicitly tell the traverser not to descend into what you just built.

(aliased t) is your node vocabulary: builders (, ) construct correctly shaped nodes and throw a readable error if you pass a malformed shape, far better than a cryptic crash three phases later. Type guards (, the optional second argument narrows by matching every property you pass) are the right tool for narrowing inside a handler; prefer them over ad hoc property checks like, which crashes with a TypeError the moment node is null or a different shape than you assumed.

Scope and binding awareness matter whenever your plugin touches identifiers. path.scope models the lexical scope chain, every Binding (variable/function/import) visible from this point and every enclosing scope. Use to rename an identifier and every reference to it consistently, without touching same named identifiers living in unrelated scopes. Use whenever you need to introduce a fresh variable, it guarantees a name that cannot collide with anything already in the file (never build "unique" names via string concatenation with, non deterministic, ugly, and not actually guaranteed unique). Use to check whether a name resolves to a local declaration (returns a Binding) or is actually a global (returns null/undefined), essential if your transform should behave differently when, say, console has been locally shadowed by a mock rather than referring to the real global.

Your handler's second argument is state: state.opts carries whatever options object the user passed via the tuple form in their config, and state.file gives access to the current BabelFile. This is how you make a plugin configurable rather than hardcoded.

An idempotent transform produces the same result whether run once or twice, a real safety property, since some pipelines run files through multiple passes. The related re traversal hazard: if your handler replaces a node with a new node of the same type it visits, the traverser sees a "fresh" node matching its own key and calls the handler again, repeat forever. Guard by checking before replacing, using exit instead of enter, or calling right after replacement.

Prove it: Write a plugin that removes every call from production builds. Use predicates (t.isCallExpression, ) to precisely identify the call shape, visit ExpressionStatement (not CallExpression directly, removing a bare CallExpression that's actually the right hand side of an assignment leaves a syntax error like ) and use. Test it with 's transformSync against explicit input/output fixture strings in a small test file (remembering in the test options so a stray project level config doesn't silently pollute the test), so you have verified, runnable evidence the transform works, not a hand waved demo.

Level 9, Source Maps and Debugging Transformed Code.

Capability: You understand the source map spec, Babel's emission of it, and how to keep it accurate through a tool chain.

Cluster: Keeping generated code debuggable across a Babel becomes bundler becomes minifier chain.

Teaching.

Compiled code is opaque without source maps, an error at "line 1, column 4823" of a bundled, minified file is meaningless without something linking it back to the line you actually wrote. A source map is a JSON file (a, version 3 is the standard) that encodes exactly that link. Its fields: sources (paths to original files, relative to the map, one entry for a lone Babel transformed file, many after bundling), sourcesContent (optional, embeds the raw text of each original file so devtools can display source without a separate network fetch, a real production privacy tradeoff, covered below), names (original identifiers, so a minifier's renamed a can still display as userName in a scope panel), and the field that does all the actual work: mappings.

mappings is a dense string, Base64 VLQ encoded, with separating generated lines and separating segments within a line. Each segment encodes up to five numbers, each relative to the previous segment (VLQ, Variable Length Quantity, a compact variable width integer encoding using continuation bits): generated column, source file index, original line, original column, and (optionally) a names index. You will basically never hand decode this, tools like the npm package and browser devtools do it for you, but understanding that it's a dense array of position pair records is essential, because a missing segment (a "hole" in the map) is the exact mechanism behind a drifting breakpoint.

Babel's generator tracks each AST node's loc (set by the parser from the original source) as it emits tokens, and feeds all those position pairs through the package to build mappings. The sourceMaps option controls output: false (default, no map), true (separate file), (base64 embedded as a comment directly in the output, convenient for things like in memory Jest transforms, but bloats the file and should essentially never be used in production), or. The link from output file to map is the trailing comment, if absent, or if it points to the wrong relative path (a common cause: nesting differently than expected), devtools loads no map regardless of whether a valid file happens to sit alongside the output.

Here is the concrete failure mode you must design against: every node the parser produced carries accurate loc/start/end pointing at the original source. But a synthesized node, anything your plugin builds from scratch with, has by default unless you explicitly copy it. The generator, seeing null, emits no map entry for that segment, a hole. If the hole covers a trivial helper, nobody notices; if a transform rewrites, say, an entire class into a constructor function and forgets to carry the original class's location, every breakpoint inside that function drifts to whatever the nearest upstream mapped anchor happens to be. The fix is, a helper copying loc, start, end (and extra) from one node to another in one call, or manually assigning for anything replacing an existing node. A practical diagnostic: diff the mappings string's length before and after adding a plugin; a shortening roughly proportional to what the plugin actually touches is fine, a dramatic shortening is a sign to audit every / call for a missing inherits.

In a real pipeline, Babel is rarely the last stage, typically Babel becomes bundler becomes minifier, each producing its own map. Composition means each tool both consumes the incoming map and merges it into its own outgoing map, so the final map still resolves all the way back to your original /, not to some intermediate bundled but unminified representation. Tools vary in how faithfully they do this: webpack's composes correctly (cheaper devtool variants like or trade fidelity for build speed and can lose column level accuracy needed for full composition); Rollup and esbuild generally compose by default; Terser requires you to explicitly pass the input source map, or it maps only back to its own (already bundled) input rather than all the way to your original source.

In Node.js, source mapped stack traces are opt in: pass (available since Node 12) to have Node translate generated positions back to original ones in error output automatically; without it, or on older Node, use the package's monkey patch on Error.prepareStackTrace.

Finally, the production tradeoff worth naming explicitly: sourcesContent ships your original source to anyone who opens devtools on your site. For internal tools that's harmless; for a production application, it can expose comments, internal logic, and variable names you didn't intend to publish. The two standard mitigations: omit sourcesContent and serve files only privately (or have your CDN 404 them, the browser only loads a map it can actually fetch, and the harmless if unfetchable sourceMappingURL comment can stay in the shipped file), or use an error tracking service's (e.g. Sentry's) upload at deploy time workflow, which stores maps server side and symbolicates stack traces without ever serving the map publicly.

Prove it: Build a project with. Load the output in devtools (or Node with ), set a breakpoint, confirm it lands on the correct original line. Then write (or modify) a plugin that builds a replacement node without copying loc, rebuild, and show the breakpoint drift, explaining the drift specifically in terms of which mappings segments are now missing or point to a stale anchor.

Level 10, Babel vs. swc/esbuild/tsc: Toolchain Architecture Decisions.

Capability: You can make and defend org level toolchain composition decisions across these tools without tribal preference.

Cluster: Choosing and composing compilers at an architect level, speed, ecosystem, type checking, and customizability as axes.

Teaching.

At this altitude the question stops being "how does Babel work" and becomes "which compiler(s) should this codebase use, and for which job." There are (at least) four genuinely distinct jobs in a modern JS/TS toolchain: transform syntax (JSX, TS syntax, decorators, new proposals becomes older/runnable JS), check types (statically verify values are used per their declared types), bundle (resolve the module graph, tree shake, split chunks), and emit declarations (produce files for downstream consumers). No single tool in this space does all four well, and the failure mode at this level isn't picking the "wrong" tool, it's picking by reputation ("Babel is old, swc is fast, done") instead of by explicit axis.

The four axes, always evaluated together:

Speed, wall clock transform time, mattering most in dev inner loop latency (save to reload) and CI wall time. Babel runs in JavaScript on Node, doing a full parse transform generate cycle per file; swc (Rust) and esbuild (Go) are native compiled and typically an order of magnitude faster on the same hardware, with the gap widest on cold starts and large codebases. Do not trust a benchmark from a two year old blog post or someone else's codebase, measure your actual files on your actual hardware before deciding this axis matters.

Ecosystem, the depth and maturity of plugins/presets/macros already written. Babel's is the oldest and deepest, CSS in JS integrations (styled components/emotion class name injection), custom in house AST codemods, years of battle tested community coverage with no real equivalent elsewhere. swc has a growing Wasm plugin story but incomplete parity; esbuild's plugin API is intentionally minimal (text in/text out, no AST access) because it's built for bundling speed, not fine grained transforms.

Type safety, whether the tool actually type checks. Babel doesn't. swc doesn't. esbuild doesn't. Only tsc type checks and can emit declaration files. This means any multi tool pipeline still needs tsc somewhere or your TypeScript is purely decorative, checked in the editor, enforced nowhere at build time. The standard pattern: as a required, parallel CI gate, while a faster tool handles actual emit.

Customizability, how deeply you can reach into the transform process. Babel's visitor pattern API (Level 8) gives full AST access with scope/binding/path utilities in plain JS/TS, no Rust required. swc's Wasm plugin interface reaches comparable power but demands Rust and is less mature. esbuild deliberately doesn't expose an AST at all.

Common compositions, all legitimate depending on context: Babel + tsc (classic, full plugin ecosystem, type checking as a separate gate; tolerable build times for most codebases, sluggish for very large ones); swc/esbuild + tsc (modern speed first, much faster emit, but you must first audit and verify every Babel plugin you currently depend on has a real equivalent, or is simply unneeded); hybrid (swc/esbuild for fast dev server HMR, Babel retained for the production build specifically because of one plugin with no native equivalent, tsc as the CI gate, a legitimate intermediate state, whose real risk is dev/prod behavioral divergence: if the two tools disagree on how some transform works, you get bugs that only surface in production); and tsc as emitter (for a published library, where correct generation matters and build once slowness is acceptable, often paired with esbuild afterward just for a faster bundled distribution artifact).

Migration risk lives specifically in parity gaps, which fall into three categories worth enumerating explicitly before any migration: (1) no equivalent exists, in house AST visitors, regex based import path rewriting, module alias resolvers beyond what your bundler natively supports; (2) behavioral parity gaps, decorator semantics (legacy TypeScript/Babel spec vs. the newer TC39 stage 3 spec are genuinely different runtime behaviors, verify, don't assume), inlining across file boundaries (a feature esbuild explicitly does not support cross module, and neither does Babel, a real portability hazard wherever it's used), TypeScript namespace merging, async generator edge cases, class field initialization order relative to super; (3) configuration surface, every integration point (webpack, Jest, Storybook, a custom script) that threads through your current Babel config needs its own verified equivalent in the new tool, and each has its own known issues list to check.

The decision record discipline, worth internalizing as a habit rather than a one off exercise: enumerate every current Babel plugin/preset; classify each by migration risk (has a native equivalent? partial? none?); decide your type check posture explicitly regardless of which emit tool wins (CI only? pre commit hook? incremental via TypeScript project references?); pilot on one contained subtree before touching the whole codebase, diffing outputs specifically for class field order, decorator metadata, async/generator shape, and source map offsets; run your full test suite against the new tool's actual output, not just against "it builds"; measure the real speed delta on your real codebase, because a sub 30% improvement may not be worth a migration requiring code changes; and write down what you chose, what you gave up, what would make you revisit it, an Architecture Decision Record a new hire could read and understand not just the decision but why the axes mattered here.

Prove it: Write an ADR for a realistic TypeScript + React codebase. For each of the four axes, state which tool you assign that job to and why. Name any specific Babel plugins the project currently uses that would block a clean migration to swc or esbuild, and state what you would functionally verify (not specific benchmark numbers, check current docs for those) before committing to the switch. The ADR should be legible to a new team member who needs to understand not just what was decided, but why.

Glossary.

@babel/cli, The command line package exposing the babel command; wraps, walks source directories, writes to an output directory.

@babel/core, The compiler engine: parsing, traversal, code generation, and the programmatic API (transformSync, etc.). Does nothing without plugins/presets.

@babel/generator, Serializes a (possibly mutated) AST back into source text, optionally emitting a source map.

@babel/parser (formerly Babylon), Reads source text, produces the AST; a hand written recursive descent parser forked from Acorn, extended for JSX/TypeScript/Flow/decorators.

@babel/plugin transform runtime, Rewrites inlined helper functions and (with corejs) built in usages into imports from /, avoiding both code duplication and global patching. The library safe polyfill strategy.

@babel/preset env, The "smart" preset that determines needed transforms/polyfills from declared targets via compat data, rather than requiring you to hand pick plugins.

@babel/preset react, Bundles the JSX transform; supports classic (React.createElement) and automatic (jsx/jsxs from ) runtimes.

@babel/preset typescript, Strips TypeScript syntax via type erasure only; performs zero type checking.

@babel/runtime / @babel/runtime corejs3, Runtime (not dev) dependencies supplying shared helper implementations and, for the corejs3 variant, non global polyfill implementations, used by.

@babel/traverse, Walks the AST depth first, invoking visitor handlers; manages Path/scope bookkeeping and exposes mutation APIs.

@babel/types, The node vocabulary: builder factories  and type guard predicates  for every AST node type.

Abstract Syntax Tree (AST), A tree representing source code's grammatical structure, stripped of whitespace/comments; every Babel phase operates on it.

automatic runtime (JSX), React 17+ JSX mode auto importing jsx/jsxs/Fragment from; no manual needed.

babel loader, Webpack loader integrating Babel into webpack's compilation pipeline.

babel.config.json, Project wide config file, root anchored, applies to the whole project (including node modules if targeted).babelrc, File relative config, scoped to the package it lives in; resolution stops at a package.json boundary.

binding, The recorded association between an identifier name and its declaring construct, tracked by Babel's scope system.

browserslist, Shared query syntax/config format for declaring target browsers/Node versions, consumed by preset env and other tools (Autoprefixer, ESLint, etc.).

classic runtime (JSX), Original JSX mode compiling to; requires React in scope in every file.

compat data, The table mapping JS features to the minimum browser/Node versions supporting them natively; preset env's core lookup source.

const enum, TypeScript construct inlining enum values at compile time; unsafe under Babel's single file model since it requires cross file type information.

core js, The comprehensive ECMAScript built in polyfill library; injected by preset env via useBuiltIns, or non globally via.

decorators, class/method annotation syntax; Babel supports both the legacy and newer TC39 decorator specs via distinct plugin configurations that must match your tsconfig.

downleveling, Converting modern syntax into older, equivalent syntax; Babel's primary function.

enter / exit, The two visitor hooks per node type; enter fires before children are visited, exit after, exit avoids re traversing freshly created child nodes.

esbuild, Extremely fast Go based bundler/transpiler; strips TS and JSX but has a minimal, non AST plugin API and no fine grained transform capability.

ESTree, The community AST shape standard (SpiderMonkey derived) that Babel's AST is a superset of.

global pollution / monkey patching, Polyfills modifying built in prototypes/globals; acceptable for apps, a hazard for published libraries.

isolatedModules, A tsconfig.json flag restricting code to patterns safely compilable one file at a time, matching Babel's per file TypeScript handling; the recommended pairing with Babel + TS.

mappings, The dense Base64 VLQ encoded string in a source map recording generated to original position correspondences.

NodePath (path), The traversal context wrapper around an AST node: parent links, scope, and mutation methods (replaceWith, remove, insertBefore).

plugin, The atomic Babel transformation unit: a function returning a visitor object.

polyfill, Runtime code implementing a missing built in; a separate concern from Babel's syntax transforms, typically supplied by core js.

preset, A curated, ordered, shareable collection of plugins (and possibly nested presets).

preset ordering (last to first), Within presets, the last array entry runs first, the classic Babel ordering gotcha.

scope, The Scope object attached to each path modeling lexical bindings visible at that point; enables safe renaming and unique identifier generation.

source map, A JSON structure mapping generated output positions back to original source positions; enables debugging transformed/minified/bundled code.

source to source compiler / transpiler, A compiler whose output is a different dialect of the same source language, not machine code.

swc, Rust based JS/TS compiler aiming for Babel behavioral parity at native speed; growing but incomplete plugin ecosystem.

syntax vs. built in, The foundational Level 1 distinction: syntax is grammar (Babel's job); built ins are runtime APIs (a polyfill's job).

syntax plugin, A plugin that only extends the parser's accepted grammar without transforming; naming convention.

transform plugin, A plugin that rewrites AST nodes, usually auto enabling its matching syntax plugin; naming convention.

tsc, The TypeScript compiler; the only tool in this ecosystem that actually type checks and can emit files.

tuple options form, The two element array config syntax; the only way to pass options to an individual plugin/preset.

type erasure, 's entire approach: strip TypeScript only syntax without checking or inferring anything.

useBuiltIns, preset env's polyfill injection option: false (none), (replace one import with the full needed set per targets), (auto inject only what each file's code actually uses).

visitor pattern, The design pattern underlying all Babel transforms: handlers keyed by node type, dispatched by a traverser walking the tree.

VLQ (Variable Length Quantity), The variable width integer encoding used inside a source map's mappings field.


Part 5. What Babel Is And Why It Exists.

What Babel Is and Why It Exists.
Source in, source out: Babel reads JavaScript and writes JavaScript, it just writes an older dialect that more environments can understand.

Tier: Beginner Lesson handle: Take a tiny modern file (arrow function, const, template literal) through the Babel REPL and CLI; read the ES5 output line by line and explain every change.

Intuition.

Imagine you wrote a letter in contemporary English, slang, contractions, modern idioms, and need to mail it to someone who learned English from a textbook printed in 1960. They can speak the language, but they will not understand "gonna," "selfie," or "DM me." You would hire a translator to rewrite your letter in plain, formal English that the 1960 reader can parse without confusion. The meaning stays identical; only the surface form changes.

Babel is that translator, but for JavaScript.

You write JavaScript using the syntax introduced in ES2015 (ES6) and later, arrow functions, const, template literals, optional chaining, nullish coalescing, class fields, and everything else. Older browsers and older versions of Node.js were shipped before those features existed. They do not understand the grammar. When your script arrives in Internet Explorer 11, or in a Node.js version that predates a particular feature, the engine throws a SyntaxError before it can run a single line of your code.

Babel's job is to rewrite your modern source file into an equivalent file using only syntax the target environment already speaks. No meaning is lost. No runtime behavior changes. The output is plain, boring, compatible JavaScript, the kind a browser from 2012 can parse and execute correctly.

Here is the key insight that this whole lesson is building toward:

Babel is a source to source compiler. It reads text, converts it to an internal representation, transforms that representation, and writes text back out. Input is JavaScript. Output is also JavaScript. It is not a bundler (it does not combine files). It is not a type checker (it does not validate your types). It is purely a syntax rewriter.

Hold that mental model. Everything else, presets, plugins, polyfills, source maps, is detail layered on top of it.

What's Actually Happening.

The problem: JavaScript moves faster than engines do.

The ECMAScript specification, the document that defines JavaScript, adds new syntax roughly once a year. Browser vendors and Node.js maintainers implement that syntax over time, but:
Users do not update their browsers instantly.
Corporate or embedded environments lock browser versions for years.
A new Node.js syntax feature does not exist in older Node.js LTS versions that production servers may be running.

The gap between "what the spec allows" and "what deployed engines support" can be several years wide. Babel was created to let developers write modern code today, then ship code that works across that entire range of engines.

Babel is a transpiler.

The word "transpiler" (a portmanteau of "translate" and "compiler") refers to a compiler whose target language is a different dialect of the same language rather than a lower level language. A traditional compiler turns C into machine code. Babel turns ES2022 JavaScript into ES5 JavaScript. Both are compilers. Babel is specifically a source to source compiler, or transpiler.

The critical distinction: syntax vs. built ins.

This is the single most important thing this lesson teaches, and it will clarify every confusing Babel error or unexpected runtime failure you encounter going forward.

Syntax is grammar. It is the set of token sequences the parser is willing to accept. Arrow functions, const, template literals, class, async/await, optional chaining, nullish coalescing, destructuring, spread, these are all syntax. If the engine does not recognize the grammar, it throws a SyntaxError before running anything.

Built ins (also called "features" or "runtime APIs") are objects, methods, and functions that must already exist in the global environment at runtime. Promise, Map, Set, Symbol, Array.prototype.includes, Object.assign, fetch, queueMicrotask, these are built ins. They are not syntax. A browser that predates Promise has no SyntaxError on, it has a ReferenceError or TypeError at runtime because Promise simply is not defined.

Babel transforms syntax. It does not supply built ins.

This is where beginners burn time. You configure Babel, your project compiles without errors, you open it in an old browser, and it still crashes, because you used Array.prototype.includes and the old browser does not have that method. That crash is not a Babel failure. Babel correctly rewrote every piece of syntax. The missing piece is a polyfill, a runtime library (typically ) that adds the missing built in methods and globals before your code runs.

Think of it this way: Babel is the translator who rewrites your letter's sentence structure. A polyfill is a glossary you staple to the front of the letter that defines words the 1960 reader has never seen. Both are needed; they solve different problems.

The distinction looks like this in code:

After Babel runs (targeting ES5), the first line is rewritten. The second line may appear almost unchanged in the output, Babel has no idea whether your target environment has Array.prototype.includes. Supplying that method is a polyfill's job. (You will learn how to configure polyfills with and in Lesson 6.)

Where Babel sits in the toolchain.

A typical modern front end build pipeline looks like this:

Babel almost always runs before the bundler, not instead of it. Many bundlers integrate Babel via a loader or plugin (e.g., for webpack). Babel handles the syntax rewriting; the bundler handles module resolution, code splitting, and asset optimization.

For server side Node.js projects, Babel may run as part of a build step that produces plain files, or it may run on the fly via during development. The pipeline is simpler, no bundler, but the role is identical: rewrite syntax so the runtime can execute it.

The Workflow (copy this).

This procedure takes you through the Babel REPL in the browser (no install needed) and then through the CLI (a real, repeatable build). Do both in order. Do not skip the REPL, reading the output side by side with the input is the fastest way to build the mental model.

Part A: Babel REPL (browser, zero setup).

Step 1. Open babeljs.io/repl in your browser.

Step 2. In the left panel (source), paste this input:

Step 3. On the left sidebar, find the Presets section. Enable env. This activates with default targets (broad compatibility, roughly ES5).

Step 4. Read the right panel (output). You will see something like:

Do not move on until you can explain every difference. The next section does this line by line.

Step 5. In the source panel, add this line at the bottom:

Look at the output. Notice that includes is passed through unchanged. Babel does not touch it. This is the syntax/built in distinction in action.

Part B: CLI (real build).

Step 6. Create a new directory and initialize a Node project:

Step 7. Install Babel core, the CLI, and the env preset:

Step 8. Create a Babel config file at the project root named babel.config.json:

The targets string is a Browserslist query meaning "browsers with more than 0.25% global usage that are still actively maintained." This is a reasonable default. You will learn to tune it precisely in Lesson 5.

Step 9. Create with the same source from Step 2 plus the includes line:

Step 10. Run Babel from the command line:

Step 11. Open. The content should match what the REPL produced. If you see the modern syntax unchanged, verify that babel.config.json is at the project root (not inside ) and that you installed the packages in Step 7.

Step 12. Run the output directly with Node to confirm it executes:

You should see:

You now have a working Babel build pipeline.

Produce the Artifact.

Here is the annotated diff, the artifact this lesson produces. Study each change until you can explain it without reading the notes.

Input (ES2015+).

Output (ES5, what Babel writes).

Line by line explanation.

Babel adds this automatically when it transforms ES modules or when is configured to target environments that benefit from strict mode. Strict mode disables several JavaScript footguns (silent errors become thrown errors, with is forbidden, duplicate parameter names are disallowed). Older engines support strict mode via this pragma even when they do not support ES6 syntax.

Two transformations happened here:
const became var. In ES5 there is no const. Block scoping, the semantic difference between const/let and var, is partially preserved by Babel, but the keyword itself must be var because that is all ES5 parsers accept.
The arrow function became a named function expression. Arrow functions do not exist in ES5. More importantly, arrow functions have a different this binding than regular functions, they capture this from the surrounding lexical scope rather than receiving a new this at each call site. Babel must preserve that semantic when it rewrites. In this simple case no this is used inside the function, so a plain function expression is sufficient. When this is used inside an arrow function, Babel typically introduces a variable in the outer scope and replaces references to this inside the function with this. That is the transform doing the right thing, not just changing keywords, but preserving semantics.

The template literal Hello, $ name! You have $ 2 + 2 messages.+"or'. Babel evaluates the structure of the template at compile time and unrolls it into concatenation that produces the identical runtime string.

Notice that is preserved as an expression rather than being folded to. Babel is a faithful rewriter, not an optimizer. It does not evaluate expressions, that is the job of a minifier or optimizer like Terser.

Again, const becomes var. The function call is unchanged, calling a function is valid ES5 syntax; only the way greet was defined needed rewriting.

Unchanged. console.log is a built in. Babel does not touch it. If your target environment has no console, that is a separate concern (and a polyfill or shim would address it, not Babel).

Pitfalls.

Pitfall 1: Forgetting that Babel does not polyfill built ins.

Symptom: Your code compiles cleanly but crashes at runtime with or.

What happened: You used a built in (Promise, fetch, Array.prototype.flat, Object.fromEntries, etc.) and expected Babel to supply it.

Fix: Babel only rewrites syntax. To add missing built ins, install and configure useBuiltIns on, or import polyfills explicitly. This is covered in detail in Lesson 6. For now, recognize the error type, a runtime TypeError/ReferenceError on a known API is almost always a missing polyfill, not a Babel misconfiguration.

Pitfall 2: Config file not found / wrong location.

Symptom: Running produces output that looks identical to input, the modern syntax is not transformed.

What happened: Babel did not find a config file, so it ran with no transforms and echoed the source unchanged. Babel will not error on a missing config, it silently does nothing.

Fix: Ensure babel.config.json (or for project scoped config) is in the project root, the directory from which you run the command. babel.config.json is the recommended format for monorepo safe, project wide configuration. If you name the file without the extension, make sure to use valid JSON5 syntax. You will learn the full config file resolution algorithm in Lesson 2.

Pitfall 3: Forgetting to install.

Symptom: Babel throws when you run the CLI.

What happened: You referenced the preset in babel.config.json but did not install it as a dev dependency.

Fix:

Each preset and plugin is a separate npm package. and are the base, they provide the pipeline machinery but zero transforms. Presets and plugins are what actually rewrite the code.

Pitfall 4: Confusing Babel with a bundler.

Symptom: You run Babel expecting it to resolve import statements and produce a single bundle. Instead you get multiple files in, and the browser errors on import because your browser either does not support ES modules or you are not using a module capable server.

What happened: Babel transforms file by file. It does not resolve cross file import paths. That is the bundler's job.

Fix: Use Babel inside a bundler (webpack, Rollup, Vite) via the appropriate loader or plugin, or add a bundler step after Babel. Alternatively, if you are targeting a modern Node.js environment that supports ES modules natively, you may not need Babel to transform import at all, configure with to leave module syntax untouched and let the runtime handle it.

Pitfall 5: Expecting Babel to check types.

Symptom: You add TypeScript to your project, configure, and are surprised when Babel does not catch type errors.

What happened: Babel strips TypeScript syntax (type annotations, interfaces, as casts) without type checking anything. It is not a TypeScript compiler. It is a syntax eraser for types.

Fix: Run (TypeScript's compiler in check only mode) as a separate step in your build pipeline, alongside Babel. Lesson 7 covers this dual tool setup in full.

Pitfall 6: Running Babel on node modules.

Symptom: The Babel CLI is painfully slow, or it transforms things it should not.

What happened: You targeted a directory that includes node modules, causing Babel to process thousands of already compiled files.

Fix: Always exclude node modules explicitly:

Or, more commonly, configure your bundler's Babel loader to exclude node modules in its exclude option. Most starter configs already do this; check if yours does.

Terms Used.

Transpiler, A compiler whose output is a different dialect of the same language rather than a lower level language. Babel is a transpiler: JavaScript in, JavaScript out.

Source to source compiler, A synonym for transpiler. Emphasizes that both input and output are high level source code rather than machine code or bytecode.

Syntax, The grammar of a language: the set of token sequences the parser will accept. New syntax (arrow functions, template literals, optional chaining) must be understood by the parser before any code runs. If the engine does not recognize it, a SyntaxError is thrown.

Built in, A runtime value that must already exist in the global environment: Promise, Map, Array.prototype.includes, fetch, etc. Built ins are not grammar, the engine can parse code that references them fine, but if they are absent, a ReferenceError or TypeError occurs at runtime.

Polyfill, A runtime library that provides a built in that the host environment is missing. Polyfills patch the global environment so your code can call Promise, includes, etc. even on old engines. Babel does not supply polyfills; is the library that does., The package that implements Babel's three phase pipeline (parse becomes transform becomes generate). It is the engine. It does nothing on its own without plugins or presets., A thin command line wrapper around that lets you run Babel against files and directories from a terminal., A preset (a curated collection of plugins) that automatically selects which syntax transforms to apply based on a declared list of target environments. You declare your targets; it decides which transforms are necessary.

babel.config.json, Babel's project wide config file format. Placed at the project root, it is picked up regardless of which file or subdirectory Babel is currently processing. Preferred over for most projects.

ES5, The ECMAScript 5 specification (published 2009), the last major version before ES2015 introduced the modern syntax everyone uses today. ES5 is widely used as the lowest common denominator compilation target because virtually every browser and Node.js version from the past decade understands it., A directive that enables strict mode, a subset of JavaScript with fewer footguns. Babel adds this when transforming ES modules because the ES module specification requires strict mode semantics.

Lexical this, The rule for arrow functions: this inside an arrow function refers to the this of the enclosing code, captured at function creation time, not at call time. This is a semantic difference from regular functions that Babel must preserve when rewriting arrow functions to function expressions.

Going Deeper.

You now have the fundamental mental model: Babel is a source to source compiler that rewrites syntax but does not supply built ins. You have seen it work in both the REPL and the CLI, and you can read the output and explain every change.

The two directions from here:

Understand the build loop more deeply. The CLI invocation you ran was one shot, run it, get output, done. Real development needs a watch mode (rebuild on every save), a canonical config file, and clarity about which config file Babel will actually load when your project has nested directories or monorepo packages. That is Lesson 2: Running Babel: CLI, Config Files, and the Build Loop.

Understand why Babel works the way it does. Behind the transforms you just witnessed is a three phase pipeline, parse, transform, generate, operating on an Abstract Syntax Tree rather than text. Lesson 3 (The AST and the Three Phase Pipeline) opens that pipeline up, shows you what the AST looks like for your greet function, and explains why operating on a tree is categorically more correct than manipulating source text with regular expressions. Once you see the AST, the plugin and preset system (Lessons 4 and 5) will feel inevitable rather than arbitrary.

Either path is valid. If you are trying to get a project building first, go to Lesson 2. If you want to understand why before you configure anything more, go to Lesson 3.


Part 6. Running Babel Config And Cli.

Running Babel: CLI, Config Files, and the Build Loop.
From playground to pipeline: Configure Babel from scratch, understand which config file wins and why, and wire a repeatable that compiles a whole directory.

Tier: Beginner Lesson handle: Stand up a minimal project with package.json, a babel.config.json, and an npm script that compiles a directory to. Demonstrate the difference in resolution behavior between babel.config.json and by adding a nested folder with its own override.

Intuition.

Imagine you have a folder of documents written in British English and you need to hand them to someone who only reads American English. You hire a translator. The translator does not staple your documents together, does not decide in what order they get read, and does not deliver them anywhere, they just convert each page one at a time, in place, and hand it back. Someone else assembles the packet and mails it.

Babel is that translator.

It reads a JavaScript file, rewrites it into a version a target environment can understand, and writes the result to disk. That's it. It does not bundle your files into one output. It does not resolve import statements across files. It does not start a dev server. Those jobs belong to Webpack, Vite, Rollup, or whatever orchestrator you wire in. Babel's job is narrow: transform one file, write one file.

The other half of the mental model is about instructions. When the translator sits down with a document, they need to know: which dialect are we targeting? Are there any house style rules? Do we override anything for documents that come from the legal department versus the marketing team?

That's your config file. Babel reads it before touching any source. Everything, which plugins run, which syntax gets downleveled, which directories are treated differently, lives in that config.

Understanding these two things (Babel transforms files; config drives transforms) lets you build a real project without surprises.

What's Actually Happening.

The packages involved.

A working Babel setup always has at least two packages:

is the compiler engine. It exposes the API that parses a file into an AST, runs transforms, and serializes the result back to JavaScript. You almost never call it directly; other tools call it on your behalf.

is the command line interface that wraps. It gives you the babel command, handles globbing source files, writes output to a destination directory, and optionally watches for changes. When you run, the CLI is doing the orchestration, walking, handing each file to, and writing the output into.

Nothing else is strictly required to run Babel. You will almost certainly add presets and plugins (L03 and L04 cover those), but the CLI and core are the minimum.

Config file formats and when they load.

Babel supports two distinct config resolution strategies, implemented through different file types. This is the most confusing part of Babel for beginners, and it has a concrete technical reason.

babel.config.json, project wide config (root level)

When Babel processes a file, it first looks for a babel.config.json (or babel.config.js, ) at the project root, the directory that contains your package.json. It does not walk up the tree looking for it; it expects it there. Once found, it applies to every file Babel compiles in that project, including files inside node modules if you explicitly tell Babel to compile them. This is the config format recommended for monorepo roots and for most application builds.

The key rule: babel.config.json is loaded once, at the root, and its scope is the entire project.

/, file relative config (per package)

When Babel compiles a file, it also walks up the directory tree from that file looking for a or. It keeps walking up until it either finds one or hits a package.json boundary (the nearest directory that contains a package.json stops the search, Babel calls this a "package boundary"). If a is found, its config is merged on top of any root config.

The key rule: is scoped to the package it lives in and applies only to files within that package. A in does not affect files in.

File relative resolution: Babel walks up from the file until it finds a or hits a package.json boundary, whichever comes first.

Why both exist

In a simple single package app, the difference barely matters. But in a monorepo with multiple packages, babel.config.json at the root sets shared defaults, and each package's adds or overrides rules specific to that package, without one package's rules bleeding into another.

In practice for single package apps: use babel.config.json. It's simpler, unambiguous, and the Babel docs explicitly recommend it for application projects.

Config file formats: JSON vs JS.

Both babel.config.json and are static JSON. They cannot contain logic or dynamic values.

If you need conditional config (e.g., different presets in test vs. production), use the variants: babel.config.js or. These export a function or object and can reference process.env.NODE ENV or any other runtime value. The tradeoff is that JS configs are not cacheable by some build tools the same way static JSON configs are; for most projects this does not matter.

What the config actually contains.

A Babel config has three primary sections:
presets, ordered lists of bundled transforms. is the most common. (Presets run last to first in the array; this is covered in L04.)
plugins, individual transforms. Run first to last, before presets.
env, config overrides keyed by NODE ENV value, merged into the base config when the environment matches.

Both presets and plugins can receive options using the tuple form: instead of a bare string, you write a two element array. The second element is the options object. This pattern comes up constantly.

Running Babel vs. running it through a bundler.

When you run directly, the CLI compiles every matching file independently. The output in mirrors the directory structure of. import statements in the compiled files are left as is (or converted to require if you configure that), Babel does not follow them.

When Babel runs inside Webpack via, or inside Vite/Rollup via their respective plugins, the bundler drives the compilation. It resolves the module graph first, then passes each file's source through Babel, then bundles the results. Babel still only sees one file at a time; the bundler is the orchestrator. The config Babel reads is the same, babel.config.json at the project root, regardless of whether you're running the CLI or a bundler loader.

This means your babel.config.json is a single source of truth. Write it once; it works the same in your CLI command, your Webpack dev server, and your Jest transform.

The Workflow (copy this).

Work through these steps in order. By the end you will have a working build loop and will have seen both config resolution behaviors with your own eyes.

Step 1, Initialize a project.

This creates package.json. Keep it open; you'll add a script in a moment.

Step 2, Install the required packages.

is included now so the config does something visible. (You will study it in depth in L05; for now treat it as "the preset that downtranspiles modern JS to older JS.")

Step 3, Create the source file.

Create:

This uses arrow functions, template literals, and, all syntax that older environments may not support.

Step 4, Create babel.config.json at the project root.

The tuple form passes options to the preset. With, Babel will only transform syntax that the last two major Chrome releases do not support. Since modern Chrome supports everything in that file, the output should look nearly identical to the input, but the config works.

To see more transforms fire, change targets to something older:

Now Babel will convert arrow functions, template literals, and into ES5 equivalents. Try both and compare.

Step 5, Add the build script to package.json.

Open package.json and add a entry:

tells the CLI to mirror the tree under. The flag is optional but essential for an iterative development loop, it recompiles any file the moment you save it.

Step 6, Run the build.

You should see output like:

Open. Compare it to. With, the output is mostly unchanged. With, you'll see replaced by a regenerator based state machine, arrow functions replaced by function, and template literals replaced by string concatenation.

Step 7, Demonstrate resolution with a nested package.

Now you will add a subdirectory with its own and watch Babel load a different config for files inside it.

Create:

Create:

This overrides the target and forces CommonJS module output for everything in.

Run the build again:

Now open. You will see the arrow function converted and the replaced by module.exports. Meanwhile, still reflects the root config (modern Chrome targeting).

This is file relative resolution in action. The in applies to files rooted in that directory; it merges on top of babel.config.json for those files, and only those files.

Important caveat: resolution stops at a package.json boundary. Because does not contain its own package.json, Babel will find and apply its. If you moved into a separate package (its own package.json), the would still apply, but now it's unambiguously scoped to that package.

Step 8, Verify the build is repeatable.

Delete and re run:

Both files should re appear. This confirms you have a clean, repeatable build loop, not a one time compilation.

Produce the Artifact.

Below is the complete minimal project structure. Use this as your reference skeleton.

package.json (relevant sections):

babel.config.json (root):

After running, you should have a directory that mirrors this structure with compiled output.

Pitfalls.

Pitfall 1, Installing but forgetting.

Symptom: Running babel gives a "command not found" error even though is installed.

Why: is the compiler API. The babel CLI command comes from. They are separate packages for a reason, tools like Webpack use directly without needing the CLI.

Fix. If you want to run it without a script, use to resolve it from.

Pitfall 2, Babel runs but the output looks identical to the input.

Symptom: looks exactly like. No transforms fired.

Why: Two common causes. First, the targets you specified already support all the syntax in your file, modern Chrome understands arrow functions natively, so there's nothing to transform. Second, you may not have any presets or plugins configured, a Babel config with empty presets and plugins arrays is valid but does nothing.

Fix: Change targets to something older ( or ) and re run. If the output still doesn't change, double check that your preset is actually listed in babel.config.json and that the file was saved.

Pitfall 3, Using instead of babel.config.json at the project root, then wondering why it doesn't apply to all files.

Symptom: A at the project root applies to most files but silently skips files in some subdirectories, or fails to apply at all to files being compiled from node modules.

Why: is file relative and stops at package.json boundaries. A at the root applies to files relative to it, but only within the same package. Certain tooling setups can also place files outside the "root" directory, causing to be ignored.

Fix: For project wide config, use babel.config.json. Move your config there and delete the. The Babel docs are unambiguous on this: for application level config, babel.config.json is the right choice.

Pitfall 4, Passing options to a preset without the tuple form.

Symptom: You write and get an error or the options are silently ignored.

Why: An array of presets is not, it's. Babel interprets each element as a separate preset. The object is not a valid preset name, so Babel throws or ignores it.

Fix: Wrap the preset and its options in a nested array (the tuple form). Each preset that needs options becomes a two element inner array.

Pitfall 5, Expecting Babel to bundle or resolve imports.

Symptom: You compile to, run, and get an error like or.

Why: Babel transformed the syntax in each file independently. If your source used ES module syntax  and you didn't configure a modules option to convert it, the output still has. Node may not handle that without additional setup. And if your code imports a file that Babel didn't compile (because it's in node modules or outside ), the resolved path points to source that Babel never touched.

Fix: To run compiled output with Node directly, add to your options, this converts to. For production, use a bundler (Webpack, Rollup, Vite) to resolve the module graph; Babel runs as a transform step inside the bundler, not before it.

Pitfall 6, not applying because of a package.json boundary you forgot about.

Symptom: You added a to a subdirectory, ran the build, but the subdirectory's files are compiled with the root config instead of the local one.

Why: If the subdirectory (or any directory between it and the root) contains a package.json, Babel's file relative resolution stops there. It treats that directory as a separate package boundary and does not continue walking up to find files from parent packages.

Fix: Either remove the package.json from the intermediate directory (if it's not really a separate package), or switch to using the overrides key in your root babel.config.json to target specific path patterns:

The overrides approach lives entirely in babel.config.json and avoids the file relative resolution model altogether.

Pitfall 7, Watching with but forgetting it doesn't clean.

Symptom: You delete a file from, but its compiled counterpart lingers in.

Why: The flag recompiles files when they change or are added. It does not watch for deletions and does not clean up stale output.

Fix: For a full clean build before releasing, always run (or the Windows equivalent: ). Some projects add a script to package.json that deletes automatically before build runs.

Terms Used.

The Babel compiler package. Exposes the programmatic API for parsing, transforming, and generating JavaScript. Does not provide a CLI command on its own.

The command line interface for Babel. Provides the babel command, handles file walking, output directory creation, and optional file watching. Calls under the hood.

A preset that bundles a large set of syntax transforms, selectively applying only those needed for your declared target environments. Introduced here; studied in depth in L05.

babel.config.json
A project wide Babel config file that lives at the project root (next to package.json). Applies to all files compiled in the project regardless of their directory. The recommended format for single package applications and monorepo roots.

/
A file relative Babel config. Applies to files in the same directory and below, but stops resolution at package.json boundaries. Useful for per package overrides in monorepos.

project root
The directory Babel considers the anchor for project wide config resolution. Babel looks for babel.config.json here. By default this is the directory containing package.json.

package boundary
Any directory containing a package.json. Babel's file relative resolution stops walking up when it hits one.

tuple form
The two element array syntax used to pass options to a Babel plugin or preset inside a config array. Example.

A flag that specifies the output directory. Babel mirrors the source directory structure inside it.

A flag that keeps the process running and recompiles files whenever they change on disk.

overrides
A babel.config.json key that lets you apply config sections conditionally to files matching specific path patterns, without relying on file relative resolution.

modules
An option to controlling how ES module syntax (import/export) is transformed. Setting it to converts to require/module.exports; setting it to false leaves module syntax untouched (useful when a bundler will handle modules).

Going Deeper.

What to study next.

Understand what Babel is actually doing to your code. When you change targets to and see become a 50 line regenerator state machine, it is natural to wonder: how does Babel know what to replace it with? The answer is the AST and the three phase pipeline. L03 walks you through that mechanism: parsing source into a tree, running visitors over the tree, and printing the result back to text. Once you have seen the AST, plugins and presets (L04) become obvious rather than magical.

Experiment with the Babel REPL. Before diving into L03, spend fifteen minutes at babeljs.io/repl. Paste your, toggle on, and switch targets from "modern" to "IE 11". Watch the output panel change in real time. This builds intuition for the transform per syntax model before you look at the underlying data structure.

Read the Babel docs on config file types. The official documentation page "Config Files" is short and precise. It uses the terms "project wide" and "file relative" in the same way this lesson does, and it lists the full set of supported filenames (babel.config.js, etc.) along with their loading rules. Verify the current behavior against docs before relying on specifics in production.

Bridge to L03.

L02 treated the pipeline as a black box: source in, compiled source out. L03 opens that box. You will learn that Babel's intermediate representation is a tree of plain JavaScript objects, the AST, and that every transform in every plugin and preset is simply a function that walks that tree and rewrites nodes. Understanding the tree is the foundation for understanding why Babel can transform syntax reliably when text manipulation tools like regex cannot.


Part 7. The Ast And The Three Phase Pipeline.

The AST and the Three Phase Pipeline.
The heart of Babel: every transform, no matter how simple or complex, is just a walk over a tree.

Tier: Novice Lesson handle: Paste several snippets into astexplorer.net (Babel parser mode) and annotate the trees: identify Identifier, VariableDeclaration, ArrowFunctionExpression, and CallExpression nodes, and trace how one source construct maps to a subtree. Then write a script that calls @babel/parser directly and prints the top level node types of a file.

Intuition.

Imagine you are a translator hired to convert a legal contract from British English to American English. You could approach this two ways.

Option A, text manipulation: scan the document character by character, swapping "colour" for "color," "whilst" for "while," and "the 3rd day of the month of March" for "March 3rd." This works, until you hit a sentence like and your regex for "whilst" also fires inside a quoted passage you were supposed to leave alone, corrupting meaning you never intended to touch.

Option B, structured understanding: first, parse the contract into a structured representation, clauses, sub clauses, defined terms, quoted passages. Then walk that structure and apply rules only to the right kinds of nodes. Quoted passages are a different node type; the rule never fires there. Precision is built in.

Babel is Option B, applied to JavaScript source code.

The Abstract Syntax Tree (AST) is Babel's structured representation of your code. It is a tree of nested objects, each describing one syntactic construct: a variable declaration, a function call, an identifier name. The tree captures the meaning of your code, its grammar, stripped of surface details like whitespace and comments. Once your code lives as a tree, you can walk it, inspect it, and rewrite any subtree with surgical precision. String replacement can never match that.

The three phase pipeline is the machinery Babel uses to get code in and out of that tree:
Parse, source text becomes AST
Transform, AST becomes modified AST
Generate, modified AST becomes source text

Every plugin, every preset, every transform in the entire Babel ecosystem plugs into exactly one of these phases (overwhelmingly the second). Understanding the pipeline means you understand where to look when something goes wrong, and where to hook in when you want to do something new.

What's Actually Happening.

Phase 1: Parse, @babel/parser.

(formerly called Babylon) is the package that reads your JavaScript source and produces an AST. It is a hand written recursive descent parser, not a tool generated one, which gives it the flexibility to handle Babel's extended syntax surface, including JSX, TypeScript annotations, decorators, and proposals that are not yet in the ECMAScript spec.

The parser works in two internal sub steps:

Lexing (tokenization): The raw character stream is broken into a flat list of tokens, the smallest meaningful units. The source string produces tokens roughly like:

Tokens carry type and value but no structural relationship. They are not a tree; they are a sequence.

Parsing: The token stream is consumed by a grammar that recognizes how tokens combine into syntactic constructs. is a VariableDeclaration containing one VariableDeclarator whose id is an Identifier and whose init is a NumericLiteral. The parser builds these nested objects and links them into a tree rooted at a File node.

The result is a plain JavaScript object that you can console.log, serialize to JSON, or inspect at astexplorer.net (select "babel" under the parser dropdown).

The Babel AST spec is a superset of the ESTree spec used by tools like ESLint and Acorn. Where ESTree and Babel diverge, Babel's nodes tend to carry richer information (for example, Babel splits string literals and template literals more explicitly, and TypeScript nodes are Babel specific).

Every node in a Babel AST shares a common shape:

The type field is the single most important field in any node, it is what the transform phase pattern matches on. The loc (location) information is what source maps consume in phase 3.

Phase 2: Transform, @babel/traverse.

Once an AST exists, plugins walk it and rewrite it. is the package that does the walking.

Traversal works via the Visitor pattern: you provide an object whose keys are node type names. When the traverser encounters a node whose type matches a key, it calls your function. This is called "entering" the node. When the traverser finishes with that node and all its descendants, it can call a second function called "exiting" the node.

The argument passed to your visitor function is not the raw node, it is a Path. A Path is a richer wrapper that knows:
The node itself (path.node)
The parent node (path.parent)
The scope chain at this location (path.scope)
Methods to replace, remove, or insert nodes (, etc.)

The scope awareness is crucial. If you are turning an arrow function into a regular function expression, you need to know whether this inside the arrow function was captured from an outer scope or not, and path.scope gives you that context. Regex on text gives you nothing.

@babel/types is the companion package that acts as the vocabulary for building and validating AST nodes. It exports a factory function for every node type in the spec:

When a plugin needs to insert new nodes into the tree, it uses factories rather than constructing raw objects by hand. This matters because factories set all required fields to valid defaults, preventing malformed nodes from reaching the generator.

Phase 3: Generate, @babel/generator.

After transform, the AST is walked a final time by. This package serializes the tree back into a string of JavaScript source code, printing each node type according to formatting rules baked into the generator.

The generator also emits a source map: a separate file (or an inline data URL) that records, for each character range in the output, which character range in the original input it came from. This mapping is what lets your browser's DevTools show you the original source when you set a breakpoint in transpiled code.

If your plugin introduces new nodes without location information, the generator cannot record a source mapping for them, a silent bug that will confuse anyone trying to debug transformed code in production. (This is covered in depth in L09.)

The full picture.

When you run, this entire pipeline runs once per file. When you use 's programmatic API, the same three phase sequence executes inside or.

The Workflow (copy this).

Step 1: See a real AST in your browser.

Open astexplorer.net. In the top toolbar:
Language: JavaScript
Parser: @babel/parser (or "babel")

Paste the following four snippets one at a time. After each paste, the right pane shows the live AST. Use the cursor: clicking on a piece of source highlights the corresponding node in the tree, and vice versa.

Snippet A, variable declaration:

Find: VariableDeclaration becomes becomes VariableDeclarator becomes id (an Identifier) and init (a StringLiteral).

Snippet B, arrow function:

Find: the VariableDeclarator's init is an ArrowFunctionExpression. Its params array holds one Identifier. Its body, because there are no curly braces, is a BinaryExpression, not a BlockStatement.

Snippet C, function call:

Find: an ExpressionStatement wrapping a CallExpression. The callee is a MemberExpression (console.log). The arguments array holds a StringLiteral and a NumericLiteral.

Snippet D, mixed:

Find: the arrow function's body is now a BlockStatement (curly braces). Inside, a TemplateLiteral node with quasis (the static string parts) and expressions (the interpolated parts).

For each snippet, annotate on paper (or a text file):
The root node type
The path from root to the deepest interesting node
At least one loc value and what it refers to in the source

Step 2: Install the packages.

Step 3: Write the introspection script.

Create inspect.mjs:
Note: is a CommonJS package that exposes its function as when imported from an ES module. If your environment gives you an error, either use and call, or rename your file to and use require.

Step 4: Create a sample file to analyze.

Create sample.js:

Step 5: Run it.

Expected shape of output (exact counts vary):

Step 6: Extend the script to print one full node.

Add this after the traverse:

Read the printed JSON and locate:
callee.type and callee.name (or callee.object / callee.property if it is a MemberExpression)
arguments array and the type of each argument
start, end, and loc, find those character offsets in sample.js

Produce the Artifact.

Your deliverable is a completed annotation sheet plus a working script. Fill in this template:

Pitfalls.

Pitfall 1: Confusing tokens with nodes.

Tokens are the lexer's output, a flat list, no structure. Nodes are the parser's output, a nested tree. You almost never work with tokens directly in Babel. If you find yourself thinking "I want to find the token for const," you actually want VariableDeclaration nodes. The tree is the interface.

Fix: Always start at astexplorer.net and find the node type first. Then write a visitor for that type.

Pitfall 2: Forgetting that 's default export behaves differently in ESM vs CJS.

Fix: In ESM contexts, the function lives at:

Or use a extension and.

Pitfall 3: Mutating path.node directly instead of using.

Node types are not settable properties. The AST is a structured object graph, changing a string on one node does not rewire the parent's reference or update scope bindings.

Fix: Use the Path API to replace nodes:

Pitfall 4: Parsing with the wrong sourceType.

If your file uses import or export, you must pass to. The default is, and the parser will throw a syntax error on the import keyword.

If you don't know which you'll be parsing, tells the parser to infer the type from the presence of import/export, but be aware this heuristic can misfire on unusual files.

Pitfall 5: Reading ast.body instead of ast.program.body.

The root node from is a File node, not a Program node. The Program is ast.program. Statements live in ast.program.body, not ast.body.

Pitfall 6: Assuming arrow function body type without checking.

An ArrowFunctionExpression body can be either a BlockStatement (when curly braces are present) or an expression node of any type (when curly braces are absent and the body is a concise expression). Many beginners write visitors that assume one or the other, then break on the other case.

Terms Used.

Abstract Syntax Tree (AST)
A tree data structure that represents the grammatical structure of source code. Each node corresponds to one syntactic construct (declaration, expression, identifier, etc.). "Abstract" because whitespace, comments, and formatting are stripped, only meaning bearing structure remains.

Token
The smallest meaningful unit produced by the lexer. A token has a type (keyword, identifier, punctuator, literal, etc.) and a value. Tokens form a flat sequence, not a tree. You rarely touch them directly in Babel.

Lexer / Tokenizer
The component that reads raw characters and emits tokens. Inside, lexing and parsing happen in the same pass, but they are conceptually distinct sub steps.

Node
One element of the AST. Has a type string, location metadata (start, end, loc), and type specific fields (e.g., a BinaryExpression has left, right, and operator).

@babel/parser
The package that implements Phase 1. Reads source text, returns a File AST node. Formerly called Babylon.

@babel/traverse
The package that implements Phase 2 traversal. Walks the AST depth first and calls your visitor functions at matching node types.

@babel/generator
The package that implements Phase 3. Serializes a (possibly modified) AST back to source text and optionally emits a source map.

@babel/types
The node vocabulary library. Exports factory functions (, etc.) and type checking predicates  for every node type in the Babel AST spec.

Visitor pattern
A design pattern where you define handlers keyed by type, and a walker calls them automatically when it encounters matching nodes. Babel's transform API is built entirely on this pattern.

Path
The rich wrapper object passed to visitor functions by. A Path knows the current node, its parent, its scope, and exposes mutation methods (replaceWith, remove, insertBefore, etc.).

Scope
The set of bindings (variable names, function names) visible at a given point in the AST. path.scope in gives you this information and is essential for writing transforms that do not break variable references.

Source map
A file (or inline blob) that records the mapping between character ranges in the output and character ranges in the original input. Used by DevTools to show original source at runtime. Produced by.

ESTree
A community standard for JavaScript AST shapes, followed by tools like ESLint and Acorn. Babel's AST is a superset of ESTree, with additional node types for JSX, TypeScript, and proposals.

sourceType
A option: (the default), (required for import/export), or (inferred). Getting this wrong is a very common first time parse error.

Going Deeper.

Read next:
The Babel AST spec, the authoritative list of every node type, its fields, and which fields are required vs. optional. Bookmark this; you will return to it every time you write a plugin.
The astexplorer.net source, studying how it renders arbitrary ASTs will deepen your intuition for tree shapes.
source code, each factory function's signature tells you exactly which fields a node requires.

Practice beyond the lesson:
Take any JavaScript file you know well, a utility module, a React component, a config file, run it through the inspect script, and explain in plain English what every top level node represents. Do this until reading an AST object feels as natural as reading the source.

Bridge to the next rung:
Now that you know what the three phases are and what the tree looks like, L04 examines how transforms are packaged: plugins are visitor objects, and presets are ordered collections of plugins. The ordering rules that determine which visitor runs first, and why it matters for correctness, follow directly from understanding phase 2 traversal.


Part 8. Presets And Plugins.

Presets and Plugins: How Transforms Are Packaged.
The building blocks, demystified: A plugin is a single transform; a preset is an ordered, shareable bundle of them, and the order is not arbitrary.

Tier: Novice Lesson handle: Build a config that combines two transform plugins plus a preset, deliberately arrange them so ordering matters, and demonstrate via before/after output that reordering changes the result.

Intuition.

Imagine you are editing a manuscript. You hand it to a team of editors, each with a specialty: one fixes passive voice, one removes em dashes, one rewrites British spelling to American. The editors work in sequence, the manuscript passes through each desk one at a time. The order matters: if the passive voice editor runs after the spelling editor has already renamed words, the passive voice rules might not recognize the newly rewritten phrases.

Now imagine you hire a managing editor whose entire job is to coordinate a known good ordering of those specialists. You hand the manuscript to the manager, and the manager routes it through the specialists in the right order without you having to spell it out. That manager is a preset.

Babel works the same way. Each plugin is one editor: it visits the AST, finds the node types it cares about, and rewrites them. A preset is a curated list of plugins shipped together so you do not have to assemble the list yourself every time. But underneath, a preset is still just plugins, run in a deterministic order.

The single most useful thing to internalize from this lesson: you can always expand a preset into its constituent plugins and reason about what happens at each step. Presets are a convenience, not a black box.

What's actually happening.

Plugins: the unit of transformation.

A plugin is a JavaScript module that exports a factory function. When Babel loads it, the factory receives the API object and returns a plain object with a visitor property. The visitor is a map from AST node type names to handler functions. During the transform phase (phase two of the three phase pipeline from L03), Babel walks the AST and, for each node it encounters, fires the handlers from every loaded plugin whose visitor declares interest in that node type.

Because every plugin operates on the same AST, passed sequentially from one to the next, a plugin can consume output that a prior plugin produced. This is the composability that makes the system powerful.

There are two families of plugin:

Syntax plugins teach the parser (Babel's, formerly "babylon") to accept syntax it would otherwise reject. They do not rewrite anything; they just flip a parser flag. You need one when you want to parse JSX without also transforming it, for instance. The package naming convention is.

Transform plugins actually rewrite AST nodes. They almost always include (or auto enable) their matching syntax plugin, because you cannot transform what you cannot parse. The convention is or (the latter for stage 3 and below proposals, though the naming conventions have evolved, check current docs).

Presets: ordered collections of plugins.

A preset module exports a factory function that returns an object with a plugins array (and optionally a presets array for nesting). When Babel processes your config, it "explodes" every preset into its plugin list and merges them with any top level plugins you declared directly.

Presets can also declare their own presets, creating a tree. Babel flattens that tree according to strict ordering rules.

The ordering rules, memorize these.

This is where nearly every "why did my output change?" debugging session begins.

Rule 1: Plugins run before presets.

If your config has both plugins and presets arrays, every plugin in the plugins array runs first, in the order listed. Only after all plugins have run does Babel begin iterating over presets.

Rule 2: Plugins run first to last.

Within the plugins array, index 0 runs before index 1, which runs before index 2, and so on. Left to right, top to bottom, as written.

Rule 3: Presets run last to first (reverse order).

Within the presets array, Babel processes the last entry first. This surprises almost everyone the first time they see it. The reason is historical: when presets were introduced, the community had already established the convention that "more specific goes last" (e.g., at index 0, a framework specific preset at index 1). Reversing the iteration order means the more specific preset runs first and produces output that the more general preset can then process. If you add a new preset at the end, it runs before everything else.

Written out as a mnemonic:

And the full order when both arrays are present:

The tuple form for passing options.

Every entry in plugins or presets can be either:
A bare string (or require reference):
A two element array (the tuple form):

The second element of the tuple is the options object passed to that specific plugin or preset. This is the only way to pass options to an individual plugin or preset in a /babel.config.json. Attempting to pass options any other way (e.g., as a sibling key in the config) has no effect.

When a preset accepts options (like does, extensively), the same tuple form applies:

Composability and locality.

Each plugin's effect is local to the nodes it visits. One plugin cannot reach into another plugin's internal state. They communicate only through the shared AST, a plugin produces a new tree shape, and subsequent plugins see that new shape. This makes the system safe to compose: plugins do not need to know about each other, only about the node types they produce and consume.

There is one exception worth knowing: plugins that share a plugin pass (a single Babel invocation) can communicate through a shared state object passed to visitor handlers. But this is an advanced pattern, L08 covers it when you write a plugin yourself.

The workflow (copy this).

This procedure builds a concrete config where ordering is observable. You will use three publicly available transform plugins (no preset yet), then add a preset, and watch how the order changes the output.

Prerequisites: Node.js installed, a directory with package.json created via.

Step 1, Install Babel core and the plugins you will use.

These three plugins all target real ES2015+ syntax that Babel can downlevel, which makes the before/after output easy to read.

Step 2, Write the input file.

Create:

This file exercises all three transforms at once:
Arrow functions, handled by
Default parameters, handled by
Template literals (Hello, $ name!plugin transform template literals

Step 3, Run with a single plugin to see a partial transform.

Create babel.config.json:

Run:

You will see template literals replaced with string concatenation, but arrow functions and default parameters remain. This isolates what one plugin does.

Step 4, Add all three plugins in a deliberate order.

Update babel.config.json:

Run again. The output should be fully ES5 compatible: no arrows, no default params, no template strings. Save this output somewhere (redirect to a file: ).

Step 5, Reorder and observe.

Now swap the arrow function and template literal plugins:

Run again and diff the outputs. For these three plugins the final result will likely be functionally identical, all three produce correct ES5 either way, because their output nodes do not overlap. This is the happy case.

Step 6, Construct a scenario where order visibly matters.

Now swap to a case where order does change output. Use the loose option on arrow function transform as a proxy for a config difference, but more illustratively, use a plugin that produces output another plugin must then process.

Consider: (install it: ) applied alongside. Class properties must be converted to constructor assignments before the class to function transform runs, because the class to function transform needs to see the constructor to hoist the assignments into it.

Create:

Try config A (wrong order, class transform before class properties):

Try config B (correct order, class properties first):

Diff the two outputs. In config A, the class plugin runs first, converts the class to a function, and by the time class properties runs the class node is gone, it has nothing to process, and may be left as an expression statement at the wrong scope or dropped. In config B, class properties runs first and folds into the constructor, then the class plugin converts the whole thing to a function cleanly.

This is the ordering rule made tangible: plugins that produce input for other plugins must run first.

Step 7, Wrap those plugins in a minimal preset and observe preset ordering.

Create a local preset file:

Now reference it from config:

Run on. The output should match config B from step 6, the preset's internal plugin order is respected exactly as written (first to last within a preset's own plugin list).

Now add a second preset and watch reverse order iteration:

Because presets run last to first, runs first, then your custom preset. For this input that is fine. But if you had a preset that depended on the output of, you would need to put it before in the array (so it runs after, given the reversal).

Produce the artifact.

Here is a complete, annotated babel.config.json that demonstrates every concept from this lesson. Fill in your own project's details where indicated.

Accompanying to compile and inspect:

Compile it:

Open and trace which plugin handled each rewrite:
No more, arrow function plugin
hoisted into constructor, class properties plugin
No more backtick strings, template literal plugin
The overall class shape may be further lowered depending on your targets

Pitfalls.

Pitfall 1: Assuming presets run top to bottom.

Mistake: You put before expecting React's JSX transform to run first.

What happens: Because presets reverse, runs first, then. For most projects this is actually fine, but if you add a custom preset after expecting it to post process env's output, it will instead pre process input before env sees it.

Fix: Internalize the mnemonic. When you need preset B to run before preset A, place B after A in the array. "Later in array = earlier to execute."

Pitfall 2: Passing options outside the tuple form.

Mistake:

What happens: spec is silently ignored. Babel does not merge top level config keys into plugin options.

Fix: Always use the tuple:

Pitfall 3: Using a transform plugin when you only need a syntax plugin.

Mistake: You are writing a Babel plugin yourself (L08) and you need to read JSX nodes but not transform them. You install and now your plugin's output goes through JSX to React.createElement conversion even though you did not want that.

What happens: The transform runs and rewrites the tree before your visitor sees the original JSX nodes (or after, depending on order, it may see nodes your code did not expect).

Fix: Use the corresponding syntax plugin  which only tells the parser to accept JSX tokens. No rewriting occurs.

Pitfall 4: Installing a plugin that a preset already includes.

Mistake: You install manually and also use with targets that include browsers requiring that transform.

What happens: The plugin runs twice, once from your plugins array (before presets) and once from inside. The second pass is a no op because the first already rewrote the nodes, so functionally it is fine. But it wastes time and signals a config hygiene problem.

Fix: Audit what a preset includes before adding explicit plugins. For, the option (covered in L05) prints every plugin it activates.

Pitfall 5: Forgetting that a transform plugin auto enables its syntax plugin.

Mistake: You add to parse class fields, and also add to transform them. You think both are required.

What happens: No error, but you have an unnecessary entry. The transform plugin already enables the syntax plugin internally.

Fix: When using a transform plugin, you do not need the corresponding syntax plugin. Only reach for a bare syntax plugin when you want to parse but explicitly not transform, for example, when writing a linter or a custom AST analysis tool.

Pitfall 6: Ordering plugins incorrectly so a dependent transform sees the wrong node type.

This is the hardest pitfall because it is often silent, the output compiles, it runs, but it is structurally different from what a correct ordering would produce.

Mistake: You rely on plugin B consuming the output of plugin A, but you list B before A.

Fix: Think about the data flow in the AST. Ask: "What node type does plugin B expect to see? Does plugin A produce that node type or consume it?" If A produces what B needs, A must come first (lower index in the plugins array).

Terms used.

Plugin
A Babel module that exports a visitor based transform. The unit of transformation. Operates on AST nodes and rewrites them during the transform phase.

Preset
A curated, shareable collection of plugins (and optionally other presets) packaged as a single installable module. A convenience layer, under the hood it is still just plugins.

Syntax plugin
A plugin whose sole job is to tell to accept a new syntax token or grammar rule. It does not rewrite anything. Naming convention.

Transform plugin
A plugin that actually rewrites AST nodes from one shape to another. Usually auto enables its matching syntax plugin. Naming convention: or.

Tuple form
The two element array notation for specifying a plugin or preset with options. The only correct way to pass options to an individual plugin or preset inside a Babel config file.

Plugin ordering (first to last)
Within the plugins array, Babel applies plugins in the order they are listed, from index 0 to the last index.

Preset ordering (last to first)
Within the presets array, Babel processes presets in reverse order, the last entry in the array runs first.

Plugin pass
A single invocation of Babel's transform phase across all plugins on one file. Plugins within the same pass share a state object if they choose to communicate through it.

Composability
The property that each plugin's effect is self contained and operates only on the shared AST. Plugins do not need to know about each other; they communicate only through the tree shape they produce and consume.

Loose mode
A per plugin option (where supported) that trades spec compliant correctness for simpler, smaller output. Always verify whether a plugin supports loose before relying on it; behavior varies by plugin.

Going deeper.

Now that you understand how transforms are packaged and ordered, the natural question is: which plugins should I even include? For most projects targeting a spread of browser versions, the answer is, and the real skill is configuring its targets so it only includes the plugins your users actually need.

L05: @babel/preset env, Targets, and Browserslist shows you how uses a browserslist query to determine which plugins to activate, how tightening targets shrinks output, and how to audit exactly which transforms fired on a given build. The ordering knowledge from this lesson is the prerequisite: once you know that is just a managed list of plugins that follows the same ordering rules you just learned, its configuration options stop feeling magic and start feeling mechanical.

Before moving on, cement this lesson by doing one manual experiment: run to confirm your install, pick any two of the three plugins from Step 4, and try both orderings on a file that uses both syntaxes. Confirm that for those two plugins, either order produces equivalent output. Then swap to the class/class properties pair from Step 6 and reproduce the ordering difference. Once you have seen the difference in a terminal window, the rules will not slip from memory.


Part 9. Preset Env Targets Browserslist.

@babel/preset env, Targets, and Browserslist.
Compile only what you need: declare your target environments and let preset env include exactly the transforms those environments require, nothing more.

Tier: Intermediate Lesson handle: Configure preset env against two different browserslist queries and diff the emitted output for the same source file, showing which transforms appear and disappear as targets change.

Intuition.

Imagine you are packing a suitcase for a trip. If you don't know where you're going, you pack everything, thick coats, swimwear, formal shoes, hiking boots. The bag is enormous. But the moment you know the destination, you can pack exactly the right clothes. Visiting a beach resort in July? Leave the coats at home.

That is precisely the job does. Before it existed, developers picked transforms by hand, usually erring on the side of including too many. The result: every project shipped ES5 output to every environment, even modern Chrome, which didn't need any of it. Babel was doing unnecessary work, the output was bigger than it needed to be, and perfectly capable browsers were being served a downgraded experience.

flips the model. Instead of "compile everything down," you declare a set of target environments, browsers, Node versions, or abstract environment names, and the preset consults a compatibility data table to figure out which JavaScript features those targets already understand natively. Only the features they can't handle get transformed. Features they already support pass through untouched.

The analogy extends further: the "destination" (your targets) can be expressed loosely or precisely. "Last 2 versions of any major browser" is a loose, always evolving destination. "Chrome 58, Firefox 57, IE 11" is a precise, pinned one. Getting this declaration right is the core skill this lesson builds.

What's actually happening.

The compatibility data table.

does not contain hardcoded logic like "arrow functions need to be compiled for browsers older than X." Instead, it relies on a package called, which is generated from the MDN browser compatibility data and the kangax compatibility table. This table maps every JavaScript syntax feature and built in to the minimum browser and Node version that supports it natively.

When you run Babel with, the preset:
Resolves your targets into a concrete set of environment versions (e.g., Chrome 121, Firefox 122, Safari 17).
Looks up each of those versions in.
For each feature, asks: "Does every environment in my target set natively support this?" If yes, the corresponding transform is skipped. If any environment in the set lacks support, the transform is included.
Returns the minimal plugin list that satisfies all targets.

The critical word is every. If you target Chrome 121 and IE 11, and IE 11 lacks arrow function support, arrow functions will be transformed, even though Chrome 121 doesn't need it. The weakest link determines what gets compiled.

How targets are specified, and the precedence chain.

There are several places you can declare targets, and they are evaluated in a specific order of precedence:

1. The targets option inside itself (highest precedence)

2. A top level targets key in babel.config.json (Babel 7.13+)

When you use the top level targets key, preset env picks it up automatically and you do not need to repeat it inside the preset options.

3. A file in the project root

4. A browserslist key in package.json

Options 3 and 4 are shared across the entire toolchain. Autoprefixer, PostCSS, ESLint's browser environment, and other tools all read from the same source. This is the most common real world setup: one canonical declaration, all tools in sync.

Precedence rule: If targets is set inside the preset options or at the top level Babel config, Babel uses it directly and does not consult the browserslist config files. If neither is set, Babel falls back to browserslist resolution. The practical implication: if you have a but also set targets in your Babel config, the file is ignored for Babel's purposes, which can cause surprising drift between what Babel compiles and what other tools target.

What a browserslist query actually means.

A browserslist query is a declarative filter over a population of browser versions, evaluated against real world usage statistics (sourced from caniuse.com's usage data). The query language has four basic classes of selectors:
Usage based, browsers with more than 0.5% global usage share
Recency based, the last 2 releases of each major browser
Named, specific named versions or release channels
Status based, exclude browsers with no official support or updates in the last 24 months

Queries compose with implicit AND for lines and explicit not negation. You can verify exactly which versions a query resolves to by running:

This outputs the concrete version list. Run this before assuming your query does what you think it does, the resolved set changes over time as new browser versions are released and old ones drop below usage thresholds.

Targeting Node.

For server side code, you often want to target Node rather than browsers. The targets option accepts a node key:

means "the Node version running this Babel process right now." This is extremely useful in test suites run with Jest or similar: you want to use whatever Node version your CI has without maintaining a separate config. The result is typically very few transforms, since recent Node versions support almost all modern syntax natively.

You can also pin a specific version: or.

The esmodules target shortcut.

Setting targets browsers that support ES modules natively (the boundary). This is a useful shortcut when you know your output will only be loaded as ES modules in modern browsers, it allows significantly less transformation, since module supporting browsers also support most ES2015+ syntax.

This target is commonly used in a differential serving setup: build two bundles, one for modern browsers  and one for legacy browsers. Serve the right one based on the client. We won't cover differential serving in detail here, but understanding esmodules is the entry point to that pattern.

How tightening vs. loosening targets changes output.

The mental model to build is directional:
Looser targets (more diverse browser versions, older minimums) becomes more transforms becomes larger output becomes broader compatibility
Tighter targets (fewer, newer browser versions) becomes fewer transforms becomes smaller output becomes narrower compatibility

"Loose" and "tight" don't refer to syntax, they refer to how demanding or lenient you are about which browsers must be supported.

The workflow (copy this).

This walkthrough has you compile the same source file against two very different target sets, inspect the output, then verify the query resolution with the browserslist CLI.

Step 0: Prerequisites.

You need Node installed. All package installs are local to a scratch directory.

Step 1: Write a source file that exercises several transforms.

Create:

This file deliberately uses syntax from several ES versions so you can see which transforms appear and disappear.

Step 2: Create a config for the modern (tight) target set.

Create babel.modern.config.json:

tells preset env not to transform ES module syntax (import/export), we want to see the syntax transforms, not module wrapping.

Step 3: Create a config for the legacy (loose) target set.

Create babel.legacy.config.json:

Including IE 11 forces the legacy set to cover a browser that supports almost nothing from ES2015+.

Step 4: Compile against both targets.

Step 5: Diff the outputs.

Or open both files side by side in your editor.

Step 6: Verify query resolution with the browserslist CLI.

Read through the version lists. Every entry is an environment Babel must serve. Notice how the legacy list includes IE 11, older Edge versions, and older mobile browsers that the modern list excludes entirely.

Produce the artifact.

After running the steps above, your folder should contain two files. Here is an annotated sketch of what to look for (your exact output will depend on the package versions installed when you run this), tight targets

In a modern only target, the file passes through almost unchanged. Babel is doing very little work because your targets already understand the source., loose targets (IE 11 included)

The legacy output is substantially longer, more variables, helper function calls ( objectWithoutProperties, asyncToGenerator), and the directive added at the top. This is the concrete cost of supporting old environments.

What to note in the diff:
Syntax that modern browsers support natively (optional chaining, nullish coalescing, arrow functions) passes through in the modern build but gets desugared in the legacy build.
Async/await is especially dramatic: the legacy transform produces a regenerator based state machine that requires a separate runtime.
The legacy build is significantly more bytes, and the added code also runs slower because it uses arguments objects and generator infrastructure instead of native async.

Add a and observe the override.

Now create a file at the project root:

Then create a babel.config.json (no explicit targets):

Run:

Babel picks up the automatically. The second command (no arguments) shows you exactly which versions Babel is targeting. Compare to both earlier outputs, it should land somewhere in between, since without IE 11 is a modern leaning but not ultra modern set.

Pitfalls.

Pitfall 1: Not knowing what your query actually resolves to.

Mistake: Writing and assuming it means "modern browsers only."

Reality: includes the last 2 versions of every browser tracked by caniuse, including browsers with tiny market share, older mobile browsers, and browsers you may not have tested.

Fix: Always run and read the full version list. If you see something unexpected (e.g., an old Samsung Internet version), decide whether you actually need to support it.

Pitfall 2: Forgetting that targets control syntax transforms only, not polyfills.

Mistake: Setting tight targets and assuming your code will therefore work in old browsers.

Reality: 's transforms handle syntax (things the parser chokes on). New built ins, Promise, Array.prototype.flatMap, Object.assign, fetch, are not syntax; they are runtime values. They require polyfills, not transforms. Even if preset env transforms all your syntax, a call to will throw a TypeError in IE 11 because IE 11 doesn't have Promise.allSettled anywhere.

Fix: Use the useBuiltIns option (covered in L06) to also inject polyfills based on your targets. But understand this is a separate concern from syntax transforms.

Pitfall 3: Conflicting target declarations.

Mistake: Having a for one set of environments and a targets option in the Babel config for a different set.

Reality: The targets option (or top level targets in Babel config) takes precedence over. If they disagree, other tools like Autoprefixer will use the set while Babel uses its own, now you have two different browser targets in one project, which is confusing and error prone.

Fix: Use a single source of truth. Put your target declaration in or, and do not set targets in the Babel config. All tools will then share the same target set.

Pitfall 4: Using (empty object) thinking it means "no targets needed".

Mistake: Setting and assuming Babel will figure out a sensible default.

Reality: An empty targets object means "no environments to support", Babel interprets this as "compile everything." The output is maximally downleveled ES5, equivalent to having no targets at all. This is almost never what you want from a modern project.

Fix: Explicitly declare your targets. If you really want ES5 output everywhere, write that intentionally: or a browserslist query that includes old IE.

Pitfall 5: Assuming is safe in production builds.

Mistake: Using in your production Babel config.

Reality: resolves to whichever Node version runs the Babel build process, typically your dev machine or CI container. If your production servers run a different Node version (older), the emitted code may use syntax that production Node doesn't support.

Fix: Pin a specific Node version that matches your production environment. Use only in test runner configs where Babel runs and executes code in the same environment.

Pitfall 6: Setting targets too loosely and ignoring bundle size.

Mistake: Including in targets because "some enterprise users might still use it" without measuring how many.

Reality: IE 11 forces an enormous number of transforms, arrow functions, template literals, destructuring, rest/spread, async/await (via regenerator), optional chaining, nullish coalescing, and more. The resulting bundle can be two to three times larger than the ES2015+ equivalent, and the regenerator runtime for async/await is alone several kilobytes. Modern browsers pay the cost for IE 11 compatibility they don't need.

Fix: Measure actual IE 11 usage in your analytics. If it's below your acceptable threshold, drop it. If you must support it, consider differential serving: a modern bundle for capable browsers, a legacy bundle for the rest.

Pitfall 7: Forgetting when using a bundler.

Mistake: Letting preset env transform ES modules to CommonJS (require/exports) when your output will be processed by Webpack or Rollup.

Reality: Bundlers like Webpack and Rollup understand ES modules natively and use the static import/export graph for tree shaking. If Babel converts them to CommonJS first, the bundler sees CommonJS and cannot tree shake, you may end up including dead code in your final bundle.

Fix: Set in preset env when your code will be consumed by a bundler. Let the bundler handle module resolution and format transformation.

Terms used.

The official Babel preset that selects transforms based on declared target environments rather than requiring you to list individual plugins.

The package that ships the compatibility table mapping JavaScript features to minimum browser/Node versions that support them natively. preset env consults this table to decide which transforms to include.

browserslist
A standard for declaring browser targets as queries. The browserslist package resolves queries to concrete version lists. Adopted by Babel, Autoprefixer, PostCSS, ESLint, and others as a shared target format.

browserslist query
A string expression (or array of expressions) describing a set of browsers using selectors like, or specific names like.

A config file at the project root that browserslist tools read by default. Serves as a single source of truth for all tools in the project.

targets option
The preset env (or top level Babel config) option that specifies target environments directly. When set, it takes precedence over any browserslist config files.

modules option
A preset env option controlling whether ES module syntax (import/export) is transformed. Set to false when a downstream bundler will handle modules. Other values include, and.

esmodules target
A shorthand target  that selects browsers supporting native ES modules. Produces minimal output, since module supporting browsers also support most ES2015+ syntax.

A target shorthand meaning "the Node version executing the Babel build right now." Safe for test configs; use a pinned version for production.

compat data query
The internal lookup preset env performs against to determine which plugins to include for a given target set.

differential serving
A deployment strategy that builds two bundles, one for modern browsers (fewer transforms, smaller) and one for legacy browsers (more transforms, larger), and serves each client the appropriate bundle.

injection
A side effect of certain transforms: when Babel converts ES modules or applies certain ES2015+ transforms to CommonJS output, it adds at the top of the emitted file.

regenerator runtime
A runtime library required when async/await is transformed for environments that don't support it natively. The transform alone is not sufficient, the runtime must be present in the bundle or loaded globally.

Going deeper.

Verify your understanding.

After completing the artifact exercise, try these extensions:
Add a single old mobile browser to your modern query, e.g. Run to see the new addition, then recompile and look for any new transforms that appeared. This gives you intuition for how one weak link target drags in transforms.
Try vs., compile against each and compare. On a modern Node installation, may leave async/await untouched; should behave similarly, but verify by checking the Node 18 release notes on what ES features were supported.
Use the debug option, add to your preset env config and recompile. Babel will log to the console which plugins were included for which targets. This is invaluable for diagnosing unexpected output.
Deliberately drop IE 11 and measure, compile once with IE 11, once without. Count the lines, or run on both output files to see the byte difference. Put a number to what IE 11 support costs.

What you have now vs. what's still missing.

At this point you can control syntax output with surgical precision. But there is a gap: even with perfectly targeted transforms, calls to built ins your old target doesn't have (Promise, fetch, Array.from, Object.entries) will fail at runtime. Syntax compilation and runtime polyfilling are two separate problems, and combining them without care leads to either bloated bundles or subtle runtime failures.

The next rung (L06) addresses exactly this: polyfills, the useBuiltIns option, and why the distinction between syntax transforms and runtime polyfills is the single most clarifying concept in the entire Babel ecosystem. Once you understand L06, you will be able to look at any "I transpiled but it still breaks" bug and immediately diagnose whether it is a syntax problem (preset env's territory) or a runtime problem (polyfill's territory).


Part 10. Polyfills Core Js Usebuiltins.

Polyfills: core js, useBuiltIns, and the Syntax/Runtime Split.
Transpiling syntax is only half the job: new built ins need runtime implementations that Babel injects from core js, not from thin air.

Tier: Intermediate Lesson handle: For one source file using a Promise and Array.prototype.includes, produce three builds, and a based build; diff what gets imported in each and write up which you'd choose for an app versus a published library, and why global pollution decides it.

Intuition.

Imagine you're moving into an old apartment. The building was rewired last year, so every outlet is in the right place and accepts modern three prong plugs, great, the wiring is "transpiled." But when you plug in your dishwasher, nothing happens. The wiring is fine; the water line doesn't exist. No amount of rewiring installs plumbing.

That's the syntax/runtime split in one sentence: Babel is the electrician, not the plumber.

When you write, Babel rewires that into a Promise based state machine, but it assumes a Promise already exists in the environment. When you call, Babel does not touch that expression at all, because it's syntactically valid in any version of JavaScript. The question is whether Array.prototype.includes is defined at runtime in the browser your user is running.

Old browsers don't have Promise. They don't have Array.prototype.includes. They don't have Map, Set, WeakRef, queueMicrotask, structuredClone, or dozens of other things that newer code takes for granted. Babel, on its own, with zero polyfill configuration, does nothing about any of this. You transpile, you ship, it crashes in IE or an old Safari, and you're confused because you thought Babel handled it.

The answer is polyfills: JavaScript files that run before your code and implement missing features by patching the global environment. The leading polyfill library for this purpose is core js. Babel doesn't write polyfills; it knows how to inject imports to core js at the right spots, based on your target environments.

That injection is controlled by a single option in: useBuiltIns. Understanding the three values of that option, false, and, and knowing when each one is appropriate, is the entire skill this lesson builds.

There's a second complication: global pollution. Classic polyfills work by modifying Array.prototype, Promise, window.fetch, and so on, they reach into the global environment and add or replace things. For an application you fully control, that's fine. For a library you publish to npm, it's a serious problem: your polyfill might silently override a version the consuming app deliberately chose, or conflict with another library's polyfill. Libraries need a different approach. That approach is, which replaces globals with local imports that never touch the outside world.

Let's make all of this precise.

What's Actually Happening.

The two kinds of "new" in JavaScript.

Every JavaScript feature you might want to use in older environments falls into one of two buckets:

Syntax, things the parser either understands or rejects. Arrow functions, optional chaining, destructuring, class fields, nullish coalescing. If the parser doesn't understand them, it throws a SyntaxError before any code runs. Babel fixes these by rewriting the syntax into equivalent older forms. After the transform, the emitted code uses only syntax the old parser accepts.

Built ins (runtime APIs), things that are syntactically valid JavaScript in any version, but whose runtime implementation may or may not exist in a given environment. Promise, Map, Set, Symbol, Array.from, Array.prototype.includes, Object.assign, String.prototype.padStart, globalThis, and so on. Old environments don't reject these with a SyntaxError; they just produce undefined or throw a TypeError at runtime when you try to use them. Babel does not fix these, that's not what it does.

Polyfills fix these. They are just JavaScript: check whether the feature exists, and if not, implement it.

core js is a comprehensive, carefully maintained library of exactly these implementations, covering essentially every built in added to the spec in recent years, with correct edge case behavior.

core js is the polyfill; Babel is the injector.

This distinction matters. Babel doesn't implement Promise. core js does. Babel's job, when configured to do so, is to figure out which core js modules your code needs and to insert the appropriate import or require statements so those implementations are loaded.

There are two versions of core js in common use (core js 2 and core js 3). Version 3 covers far more of the modern spec and is what you should use for any new project. When you configure Babel, you specify (or a more specific version like ) so that Babel knows which modules exist in the installed package and injects the right paths. Pinning the corejs version in your Babel config is not optional, if the version in your config doesn't match the package you installed, you'll get runtime errors about missing modules or silently miss polyfills.

useBuiltIns: the three modes.

(the default).

Babel does nothing about polyfills. Zero imports are injected. This is correct when: you're handling polyfills entirely outside of Babel (e.g., loading a CDN polyfill bundle unconditionally), or you've already decided you don't need them, or you're writing a library and managing this separately.

Most people who "thought Babel was handling it" were implicitly using this mode without realizing it.

You place exactly one import at the top of your application entry point.

Babel's transform replaces that single import with a precise list of imports, one per needed core js module, based on your browserslist targets. Instead of loading all of core js, you load only the subset your targets actually require.

For example, if your target is "last 2 Chrome versions", Chrome already has Promise and Map, so those modules won't be included. If your target includes IE 11, they will.

Key properties of entry mode:
The replacement happens once, at the location of your import statement.
Every polyfill your targets might need is included, regardless of whether your code actually uses it. This is intentional: it makes the polyfill set predictable and complete for the environment.
You must actually write that import statement in your entry file. If you forget it, Babel has nothing to replace and no polyfills are injected.
It can produce a larger bundle than usage because it includes things your code doesn't use, but it's maximally safe.

Babel analyzes each file as it transforms it and injects only the polyfills that file actually uses. No manual import statement required in your code.

For a file that contains:

Babel (targeting IE 11) would inject something like:

at the top of that file, automatically, before the rest of the code.

Key properties of usage mode:
Minimal bundle: only polyfills actually referenced in your code are included.
Automatic: no manual import to maintain.
Analysis is static: Babel looks at what you wrote, not what executes at runtime. If you call a utility function from a third party library that internally uses Map, and your code never says Map, Babel won't polyfill Map for that. This is the primary risk of usage mode, it's excellent for your own code, but third party packages may assume features exist that your targets don't have.
You can partially mitigate the third party risk by including node modules in Babel's transform scope, though this significantly increases build time.

Pinning the core js version.

Your Babel config must declare which version of core js you have installed:

If you specify but haven't run, you'll get module not found errors at runtime. If you specify but installed version 3, you'll get the wrong import paths. Always verify both sides match.

The global pollution problem.

Every polyfill strategy described so far, whether entry or usage, works by modifying global objects. Array.prototype.includes is added to Array.prototype. Promise is added to globalThis. This is called global patching or monkey patching.

For an application (a website, a web app, a CLI tool you control end to end), this is completely acceptable. You own the entire runtime, you can decide what's in it, and there's no one above you to conflict with.

For a library you publish to npm, it's a serious problem:
Version conflicts. Your polyfill may implement Promise differently than the version the app author chose. Whichever loads last wins, silently.
Hidden side effects. Consumers who import your library don't expect their global environment to be modified as a side effect. It's surprising and hard to debug.
Bundler deduplication failures. When two packages each patch Array.prototype.includes, deduplication can't help, both run.

The npm ecosystem norm is: published libraries must not patch globals. If your library needs a polyfill, consumers should control how and when it loads.

@babel/plugin transform runtime: the library answer.

solves both the global pollution problem and a secondary problem: Babel helper code duplication.

When Babel transforms classes, generators, and other complex syntax, it emits helper functions, small runtime utilities with names like classCallCheck, asyncToGenerator, objectSpread. Without, a copy of each helper is inlined into every file that needs it. In a large project, this adds up to significant duplication.

replaces each inlined helper with an import from:

That's the helper deduplication benefit. But it also handles polyfills.

When you configure with, it replaces usages of global built ins with imports from:

The global Promise is never touched. The consumer's environment is never patched. Your library gets a working Promise implementation without inflicting it on anyone else.

The packages involved, the Babel plugin (devDependency), the shared helpers (regular dependency, goes in your bundle), helpers + non global polyfill implementations (regular dependency, goes in your bundle)

Note that and are runtime dependencies, not dev dependencies. They need to ship with your library or app because the transformed code imports from them.

What core js does NOT cover: fetch.

A common misconception: people assume that if a browser API is "new," core js polyfills it. core js covers the ECMAScript specification, language built ins like Promise, Map, Set, Array.prototype.flat, Object.fromEntries, globalThis. It does not cover Web APIs: fetch, IntersectionObserver, ResizeObserver, WebRTC, and so on. Those live in different polyfill packages (e.g., or for fetch). Don't expect Babel + core js to make fetch available in IE 11, you need a separate polyfill for that.

The Workflow (copy this).

This workflow walks you through producing all three builds for a single source file and comparing their output.

Prerequisites: Node.js installed, a project directory, npm or yarn.

Step 1: Set up the project.

Step 2: Write the source file.

Create:

This file exercises both dimensions: syntax (arrow functions) and runtime built ins (Promise.includes).

Step 3: Configure browserslist targets.

Create at the project root:

This is a deliberately wide target set. IE 11 lacks both Promise and Array.prototype.includes, so the polyfill injection will be visible.

Step 4: Build 1, useBuiltIns: 'entry'.

Create babel.entry.config.js:

Create your entry file with the import statement at the top. Modify temporarily, or create:

Run the build:

Open. At the top, you'll see a block of calls, potentially dozens of them, covering every feature your targets lack, whether or not your code uses them. The line is gone, replaced by this explicit list.

Step 5: Build 2, useBuiltIns: 'usage'.

Create babel.usage.config.js:

Run the build on the original source (no manual import needed):

Open. You'll see a much shorter import list at the top, likely just two entries:

Only the two built ins your code actually references. The arrow function was transformed syntactically but required no polyfill.

Step 6: Build 3, transform runtime (library mode).

Create babel.runtime.config.js:

Run the build:

Open. You'll see imports like:

Critically: no global patching. Promise is not installed on globalThis. Array.prototype is not touched. The polyfill implementations are imported as local variables and used locally in this file only.

Step 7: Compare and decide.

Make a simple comparison table in your notes:

Produce the Artifact.

Below is the complete working setup you should be able to reproduce from scratch. File tree:

src/index.js (the shared source for usage and runtime builds):

src/entry index.js (adds the entry import):

babel.entry.config.js:

babel.usage.config.js:

babel.runtime.config.js.browserslistrc:

Your written analysis (the actual deliverable):

After running all three builds, write a short comparison, you're aiming for something like this structure:

Completing this artifact, actually running the three builds and writing the comparison, is how you internalize the distinctions. Reading alone won't do it.

Pitfalls.

Pitfall 1: Forgetting the in entry mode.

Symptom: You set and nothing changes in your output, no polyfill imports appear.

Cause: Babel replaces a specific import statement. If you don't write it, there's nothing to replace.

Fix: Add (for core js 3) as the very first line of your application entry file. Do not add it to library files or every file, just the entry point.

Pitfall 2: corejs version mismatch.

Symptom: Build succeeds, but you get at runtime, or polyfills silently don't load.

Cause: in your Babel config but installed, or vice versa. Babel generates import paths for the version you declared, not the version you installed.

Fix: and set in your config. Or pin to an exact sub version if you need to. Verify with.

Pitfall 3: Using useBuiltIns in a library.

Symptom: Users of your library report unexpected behavior in their app, or your library conflicts with their polyfill setup.

Cause: You used or in a library build. Both modes globally patch the environment. Your consumers did not consent to this.

Fix: Remove useBuiltIns from your library's Babel config. Add with. Add as a regular (not dev) dependency so it's available when consumers use your library.

Pitfall 4: Thinking usage mode covers third party packages.

Symptom: Your code works in modern browsers but breaks in old ones in ways that trace to a library you're using, even though you have.

Cause: usage analyzes only the files Babel processes. By default, node modules is excluded from Babel's transform. If a third party package calls internally and your target browser doesn't have it, usage won't inject that polyfill because Babel never analyzed that file.

Fix (option A): Switch to so you get a complete polyfill set for your targets, regardless of which file uses what.

Fix (option B): Include node modules in Babel's transform scope, but be aware this substantially increases build time and may break packages that aren't designed to be re transformed.

Fix (option C): Manually import the specific missing polyfills at your entry point.

Pitfall 5: fetch is not in core js.

Symptom: You've added core js, your Promise and Map work fine, but fetch still throws in old browsers.

Cause: fetch is a Web API, not an ECMAScript built in. core js only covers the ECMAScript spec.

Fix: Add a separate fetch polyfill. and are common choices. Import it in your entry file alongside core js.

Pitfall 6: Using transform runtime in an app and forgetting useBuiltIns.

Symptom: You added to your app config (maybe for helper deduplication), but old browsers still break on built ins.

Cause: and useBuiltIns serve different polyfill purposes and are not interchangeable in an app context. with corejs makes polyfills local, good for libraries. Apps want globals, and useBuiltIns is the lever for that.

Fix for apps: Use useBuiltIns for polyfill injection. You can still use without the corejs option for helper deduplication only:

Pitfall 7: Forgetting @babel/runtime corejs3 as a real dependency.

Symptom: Works in development, breaks in production. Module not found errors referencing.

Cause: You added as a devDependency instead of a dependency.

Fix: (not ). It's a runtime dependency, it must be available when your code executes, not just when it builds.

Terms Used.

Polyfill, A piece of JavaScript that implements a feature the current environment doesn't have, typically by patching global objects. A polyfill makes old code behave as if it were a newer environment.

core js, The de facto standard polyfill library for ECMAScript built ins. Provides implementations of Promise, Map, Set, Array.prototype.flat, and hundreds of other spec features. Does not cover Web APIs.

built in, A value, function, or method that is part of the JavaScript language specification and expected to exist at runtime: Promise, Map, Array.from, Object.assign, Symbol, etc. Contrast with syntax, which is a grammatical feature of the language.

syntax transform, Babel's core capability: rewriting code that uses newer grammatical forms (arrow functions, destructuring, class fields) into equivalent older code. Does not polyfill runtime APIs.

useBuiltIns: false, Default. Babel injects no polyfills.

useBuiltIns: 'entry', Babel replaces a single at the application entry point with the complete set of polyfill modules needed by the declared browserslist targets.

useBuiltIns: 'usage', Babel analyzes each file and injects only the polyfill imports that file actually uses, based on declared targets.

corejs, The Babel config option that tells preset env which version of the core js package you have installed. Must match the installed version or imports will point to wrong paths.

global patching / monkey patching, Modifying a globally shared object (like Array.prototype or globalThis.Promise) to add or replace behavior. Fine for apps; problematic for libraries.

@babel/plugin transform runtime, A Babel plugin that replaces inlined helper functions with imports from, and optionally replaces global built in references with local imports from.

@babel/runtime, The package that supplies shared Babel helper implementations. A runtime (non dev) dependency.

@babel/runtime corejs3, Like but includes non global polyfill implementations for built ins, used by when is set. A runtime dependency.

helper deduplication, The secondary benefit of: instead of inlining a copy of classCallCheck in every file, a single import is used, reducing total bundle size.

Web API, Browser provided APIs like fetch, IntersectionObserver, localStorage, WebSocket. Not part of the ECMAScript spec; not covered by core js.

Going Deeper.

With the syntax/runtime split internalized and a working polyfill strategy for both apps and libraries, the next natural question is: what happens when you're not compiling plain JavaScript at all?

The two most common cases, JSX (React's XML in JS syntax) and TypeScript, both require Babel to handle syntax it didn't originally know about. JSX is transformed by Babel into function calls. TypeScript is handled by stripping types and ignoring them entirely. Each has its own preset, its own caveats, and a crucial design decision about how type checking integrates with (or rather, stays separate from) your Babel build.

Lesson 7, JSX and TypeScript Transforms covers exactly this: how Babel ingests foreign syntax by erasing or rewriting it, why Babel will happily compile TypeScript without checking a single type, and how to wire a build where Babel compiles and tsc guards.

The single most important thing to remember as you cross that bridge: the absence of type errors in your Babel output tells you nothing about whether your TypeScript is correct. That's not a bug, it's a deliberate architectural choice. Lesson 7 explains why, and what to do about it.


Part 11. Jsx And Typescript Transforms.

JSX and TypeScript Transforms.
Babel as a syntax stripper: Babel compiles JSX to function calls and erases TypeScript types, it does neither rendering nor type checking.

Tier: Advanced Lesson handle: Set up a build that handles and through + (automatic runtime), demonstrate JSX lowering in the output, and prove Babel does not type check by showing a deliberate type error compiles cleanly while flags it.

Intuition.

Imagine you are a printing press operator in 1850. A typesetter hands you a manuscript written partly in English and partly in shorthand notation that only certain compositors understand. Your job is not to understand the manuscript, not to check whether the arguments are logically sound or whether the shorthand is being used correctly. Your only job is to convert the shorthand symbols into plain English equivalents so that the press can print it. You are a mechanical translator, not an editor.

That is exactly what Babel does with JSX and TypeScript.

JSX is shorthand. is not valid JavaScript, no JavaScript engine in existence can parse it. Babel converts it into a plain function call: (or the newer under the automatic runtime). The browser never sees angle brackets. It only ever sees function calls.

TypeScript is annotation., readonly, none of these affect runtime behavior. When Babel processes a TypeScript file, it reads the file character by character, keeps everything that is valid JavaScript, and throws away everything that is a TypeScript annotation. It does this without knowing anything about your types. It does not know whether user.id is actually a number. It does not know whether you forgot to implement a required interface member. It does not care. It just erases the annotations and moves on.

This is both the source of Babel's speed advantage over tsc for emit only work, and the source of the most common production bugs teams hit when they first adopt Babel for TypeScript: the build passes; the types are wrong; the bug ships.

Internalizing this distinction, Babel transforms syntax, tsc checks types, is the entire lesson. Everything else is plumbing.

What's actually happening.

JSX: from angle brackets to function calls.

When the Babel parser encounters a or file, the JSX plugin extends the parser's grammar to treat angle bracket syntax as a first class node type in the AST. The resulting AST node is called a JSXElement. It has a openingElement, optional children, and a closingElement, a tree of JSX specific node types that JavaScript's own grammar does not define.

(or the underlying ) then visits each JSXElement node and rewrites it as a CallExpression. Two compilation modes exist:

Classic runtime (the historical default):

The classic mode requires React to be in scope on every file that uses JSX. That is why, before React 17, every file started with, not because you called React anywhere visible, but because the compiled output would reference it.

Automatic runtime (current default):

With, Babel inserts the import of jsx or jsxs (for elements with multiple children) at the top of the file. You no longer need to import React in every file just for the transform to work. This is the mode you should use for all new projects targeting React 17 or later (check the React docs for the minimum version that ships ).

Fragments  compile to React.Fragment calls under classic, or to the Fragment export from under automatic.

Development niceties: When is set (usually keyed off NODE ENV), adds self and source props to each JSX element. These props carry the file path and line number where the element was defined, which is what powers React DevTools' "click to open in editor" feature and more precise stack traces in error overlays.

TypeScript: erasure, not compilation.

(or the underlying ) does something conceptually simpler than you might expect: it strips everything that is TypeScript only syntax, leaving valid JavaScript behind.

What gets stripped:
Type annotations on variables, parameters, and return types,
Interface and type alias declarations,
Type only imports and exports:
Generic type parameters on function calls: becomes
Type assertions: becomes value, becomes value
Non null assertions: becomes user.name
Access modifiers on class members: private, protected, public, readonly (the member remains; the modifier is removed)
Abstract class and method markers
Decorators with type only semantics (see pitfalls)

What Babel's TypeScript plugin cannot do:
Emit declaration files. There is no type information to emit from.
Check whether a type assertion is valid.
Evaluate members (more on this below).
Understand namespace merging at the type level.
Run any TypeScript compiler diagnostic.

The practical result: every TypeScript file Babel processes compiles in isolation. The plugin has no project wide context. It cannot follow imports to understand what type a value has. It cannot resolve ambient declarations. It operates purely on the syntax of the single file in front of it, which is exactly what makes it fast and exactly what makes it dangerous if used without a separate type checking pass.

The isolatedModules constraint.

Because Babel compiles files one at a time, any TypeScript feature that requires cross file type information to emit correctly is off limits. The TypeScript compiler has a flag, that enforces this same constraint: it makes tsc itself error on code that would be unsafe to compile in isolation.

You should always enable in your tsconfig.json when using Babel as the TypeScript emitter. This turns the invisible footgun into a visible compile time error, from tsc, not from Babel.

The most common isolatedModules violations:
Re exporting a type without the type keyword: when Foo is a type. Safe form.
Using a (see pitfalls).
Using ambient module augmentation in a file that has no imports or exports (becomes a script, not a module).

The preset react + preset typescript interaction.

When both presets are active, Babel first strips TypeScript syntax (making the file valid JSX), then transforms JSX syntax (making the file valid JavaScript). Preset order in Babel runs last to first in the array, so in your config:

runs first (it is last in the array), then, then. The TypeScript erasure happens before the JSX transform sees the file. This ordering is correct and intentional. If you reverse them, the JSX transform will encounter TypeScript generics it cannot parse as JSX attributes.

Actual execution order for a file, despite being listed first in the config array, presets run last to first.

The workflow (copy this).

This is the full procedure for wiring up a project that compiles / with Babel and type checks with tsc.

Step 1, Initialize the project

Step 2, Install Babel packages

Step 3, Install React (needed at runtime for the automatic JSX runtime)

Step 4, Install TypeScript (for the type checking step only; not used to emit)

Step 5, Write babel.config.json

Note: is used here for simplicity. In a browser project you would replace this with a Browserslist query (see L05).

Step 6, Write tsconfig.json

Key settings to understand, tells tsc to leave JSX syntax alone (since Babel, not tsc, is handling it). Without this, tsc would try to transform JSX itself., tells tsc to check types but write no files. Babel owns emit., flags code that is unsafe to compile in isolation, matching Babel's actual compilation model., enables the full suite of strict type checks. This is where the safety comes from.

Step 7, Create source files

Create with the files described in the next section.

Step 8, Add scripts to package.json

The flag is important: Babel's CLI defaults to only. You must explicitly tell it to process and files.

Step 9, Run and compare

Produce the artifact.

Create these four files under., a type only module to exercise, a typed React component, a component that uses Button, plus a deliberate type error, an entry point (plain, no JSX)

Now run the build and inspect. You will see something like:

Notice what happened:
is gone entirely, it was a type only import.
The is gone, erased as a type declaration.
The type annotations on the function parameters  are gone, only the default value remains.
The JSX is replaced with, a call to the automatic runtime.
was never needed, the automatic runtime import was inserted by Babel.

Now run the typecheck and observe:

tsc catches the error. Babel did not. This is the lesson.

Pitfalls.

Pitfall 1, the silent breakage.

TypeScript's is a feature where enum values are inlined at every usage site by the TypeScript compiler. Given:

Babel does not know the values of Direction.Up. It cannot inline them because doing so requires type information from the declaration. By default, Babel emits a runtime reference to Direction.Up, which will throw a ReferenceError because Direction was never declared as a runtime value, only as a type.

The fix: Replace with a plain enum (which generates a runtime object), or with a const object:

Alternatively, use the community plugin, which handles the inline substitution. Verify the plugin's maintenance status before adopting it.

Pitfall 2: TypeScript namespace with runtime behavior.

namespace declarations that contain runtime values (functions, classes, variables, not just types) generate a runtime IIFE in tsc's output. Babel's erasure pass handles simple cases, but namespace merging, where the same namespace name appears across multiple declarations or files, requires cross file understanding that Babel cannot perform.

The fix: Avoid namespace for runtime code. Use ES modules (named exports) instead. Namespaces with only type contents are fine; Babel erases them completely. will flag dangerous cases.

Pitfall 3: Decorators version mismatch.

TypeScript and Babel have had separate, historically incompatible decorator implementations. The TC39 decorator proposal has gone through significant revision. Babel ships support for the legacy decorator proposal (used by Angular, some NestJS setups, and older TypeScript configs with ) and for the current TC39 stage 3 proposal, but these are different plugins with different behavior.

If you use decorators, you must explicitly choose a decorator plugin and ensure your tsconfig.json matches (or does not conflict). Mixing the wrong plugin version with the wrong tsconfig setting produces decorators that appear to work but behave incorrectly at runtime in subtle ways.

The fix: Identify which decorator spec your codebase uses. If it is the legacy spec ( in tsconfig), use with. If it is the TC39 stage 3 spec, use the appropriate plugin version. Check Babel's current documentation, decorator support has been in active flux and the correct configuration changes across Babel major versions.

Pitfall 4: Forgetting on the CLI.

Running with no flag will silently skip every and file. You will get an empty directory (or one with only files) and no error message. This is the most common "Babel isn't working" complaint for TypeScript projects using the CLI.

The fix: Always pass (adjust to what your project actually uses). Or use a bundler (Webpack, Vite, Rollup) that drives Babel through a loader, which handles extension resolution for you.

Pitfall 5: Running only the build, never the typecheck.

When your pipeline is (Babel), it always succeeds on type errors. If you only ever run, you are getting none of the safety TypeScript promises. This is especially dangerous in CI.

The fix: Make type checking a required step in CI. The script in the workflow above runs before babel. In CI, run, not. Some teams run in watch mode in a separate terminal during development and rely on editor integration (VS Code's TypeScript language server) for inline feedback, but CI must always enforce it.

Pitfall 6: in tsconfig conflicts with automatic runtime.

If tsconfig.json has (the old classic runtime setting) and your Babel config uses, tsc will emit a diagnostic warning about missing React imports during its type checking pass, even though Babel handles the imports correctly. The types and the transform are misaligned.

The fix: Set in tsconfig.json when using in Babel. This tells tsc's type checker to use the automatic runtime's type definitions (which come from 's JSX namespace). Alternatively, is always safe, it tells tsc to leave JSX alone and trust the downstream tool.

Pitfall 7: Type only imports without the type keyword.

Before TypeScript 3.8 (which introduced ), you imported types and values with the same syntax. With, TypeScript requires that re exports of type only symbols use the type keyword. Without it, Babel might emit an import statement for a module that has no runtime exports, causing a runtime crash or an empty import.

The fix: Enable so tsc catches these at type check time. Use and consistently for type only symbols.

Terms used.

JSX (JavaScript XML): A syntax extension to JavaScript that allows writing HTML like markup inline. Not valid JavaScript; must be transformed before execution. Defined in the JSX specification (not the JavaScript specification).

JSXElement: The AST node type Babel uses to represent a JSX expression like. Babel's JSX parser plugin extends the base parser grammar to produce these nodes.

Classic runtime: The original JSX compilation mode that transforms into. Requires React to be in scope in every JSX file.

Automatic runtime: The newer JSX compilation mode (React 17+) that transforms into and auto inserts the import of jsx from. No manual needed.: A package (shipped with React 17+) that exports the jsx, jsxs, and Fragment helpers used by the automatic runtime. Babel imports from this package automatically when is set.: The Babel preset that packages the JSX transform plugin (and optionally the development mode plugin for source/ self annotations).: The Babel preset that packages the TypeScript erasure plugin. Strips all TypeScript specific syntax from a file without performing type checking.

Type erasure: The process of removing type annotations, type declarations, and type only constructs from a TypeScript file, leaving valid JavaScript behind. Babel's approach to TypeScript is purely erasure based.

isolatedModules: A TypeScript compiler option that enforces per file compilation safety. Enables tsc to flag code that cannot be correctly compiled without cross file type information, exactly the constraint Babel's TypeScript plugin operates under.

noEmit: A TypeScript compiler option that runs all type checks but writes no output files. Used when Babel (not tsc) owns the emit step.: A tsconfig.json setting that tells tsc to leave JSX syntax in the output unchanged, delegating its transformation to a downstream tool like Babel.: A TypeScript only construct where enum values are inlined at every usage site by the TypeScript compiler. Unsafe with Babel because Babel has no type information to perform the inlining.

/: TypeScript syntax for imports and exports that are guaranteed to be type only. Babel erases them entirely. Required under isolatedModules when re exporting type symbols.

source / self: Development mode props injected by onto JSX elements. Carry file path, line number, and component reference for better DevTools integration.

Going deeper.

You now have the mental model, Babel transforms syntax, tsc checks types, and the wiring to put them in parallel. The two natural next steps pull in different directions.

On the JSX side: Explore how handles edge cases, fragments, spread attributes, and the difference between how children are represented in createElement versus the automatic runtime's jsxs. Reading the compiled output of increasingly complex JSX is the fastest way to build intuition for what the runtime actually receives.

On the TypeScript side: Study alongside. In a mature project, these run in parallel in separate terminals: Babel hot reloads the running app; tsc type checks in the background and surfaces errors in the editor. Understanding how to integrate this into a dev server (Webpack's, Vite's, or a standalone process) is the practical skill that makes the dual tool approach comfortable day to day.

Bridge to L08: You have been using Babel as a consumer of plugins, presets that package transforms written by others. The next rung flips the perspective. L08, Writing a Plugin: The Visitor Pattern, shows you how to write a transform yourself: how to implement a visitor, how to manipulate AST nodes through paths, how to reason about scope, and how to test your plugin against fixtures. Everything you have seen Babel do to JSX and TypeScript was built with exactly those primitives.


Part 12. Writing A Plugin Visitor Pattern.

Writing a Plugin: The Visitor Pattern.
From user to author: implement a verified, scope aware Babel plugin using the visitor pattern, path manipulation, and @babel/types builders.

Tier: Advanced Lesson handle: Write a small but real Babel plugin, one that strips calls in production, using path manipulation and builders, tested with 's transformSync over input/output fixtures so the transform is verified, not just hand waved.

Intuition.

Picture a team of surgeons operating on a patient, except the patient is your source code turned into a tree, and each surgeon specializes in exactly one kind of tissue. The first surgeon handles only liver cells; the second, only kidney cells. Neither surgeon roams around looking for work, they sit still, and the hospital (Babel's traversal engine) walks the patient past each one in the correct order. When a surgeon sees their tissue type, they act. When they don't, the patient glides past untouched.

That is the visitor pattern. Your plugin says: "When you walk past a CallExpression node, call this function." Babel's traverser does the walking. Your function does the surgery, inspecting, replacing, or removing the node it receives.

The subtlety that trips most first time plugin authors is confusing the node with the path. A node is raw data: it knows its type, its children, maybe its source location. A path is the node in context: it knows its parent, its siblings, the scope it lives in, and it carries the methods, replaceWith, remove, insertBefore, skip, that let you mutate the tree safely without breaking the traverser's bookkeeping. You never mutate nodes directly. You always go through the path.

Here is the concrete thing you will build: a plugin called. It removes every, and any other call from your source, leaving the rest of the file untouched. It is small enough to fit in one screen, real enough to be useful in a production build pipeline, and it exercises every concept this lesson covers.

What's actually happening.

The plugin shape.

A Babel plugin is a function that receives the API object and returns a plain object with a visitor property:

The api object gives you references to (as api.types or conventionally destructured as t), the current Babel version, and utility helpers. Most plugins destructure it immediately:

The traversal and the visitor.

When Babel traverses the AST, it visits every node twice: once on the way in (entering the subtree rooted at that node) and once on the way out (after all children have been visited). By default, a bare function in your visitor is the enter handler:

You can be explicit using object notation:

Why does exit matter? If your transform produces new nodes and you handle them in enter, you risk re visiting nodes you just created, an infinite loop hazard. Handling in exit means children have already been transformed; your newly inserted nodes won't be re traversed by that same visitor pass unless you explicitly call path.traverse again. For the strip console plugin, enter is fine because we are only removing nodes, never inserting ones that need further transformation.

The path abstraction.

A NodePath (the object your handler receives) carries:

You should never do or mutate path.node properties by hand unless has no builder for what you need. Always prefer the path API.

@babel/types: validated node construction.

(aliased as t throughout Babel's ecosystem) serves two purposes:
Builders, factory functions that produce correctly shaped AST nodes. Each builder validates its arguments and throws a readable error if you pass the wrong shape, which is far better than a cryptic crash during code generation.
Type guards, boolean predicates that check node shapes. The second argument is an optional shape check: every property you pass must match. These are the right tool for narrowing inside a visitor handler.

For the strip console plugin, you need two guards, to verify the callee is something.something, to verify the object is literally console

Scope and binding awareness.

The path.scope object is Babel's model of the lexical scope chain. It knows every binding introduced in the current scope and every outer scope. You need it whenever you:
Rename an identifier, instead of blindly replacing every occurrence of x, call. Babel tracks all references and renames them consistently without touching unrelated x identifiers in sibling scopes.
Generate a fresh name, returns an Identifier node whose name is guaranteed unique within this file.
Check whether a binding is used, returns a Binding object; tells you if any reference to it exists.

For strip console, scope awareness is light: we are removing nodes, not renaming things. But any plugin that introduces new variable declarations must use generateUidIdentifier to avoid shadowing a name the user already uses.

State and plugin options.

Your visitor handlers receive a second argument, state:

state.opts is the options object the user passed in the config. For a plugin configured as:

state.opts would be. This lets you make behavior configurable without hardcoding.

state.file gives you the current BabelFile, useful for emitting warnings or reading file metadata.

Idempotency and the re traversal hazard.

A transform is idempotent if running it twice produces the same result as running it once. This is a practical safety property: Babel pipelines sometimes run the same file through multiple passes, and a non idempotent transform creates subtle bugs.

The re traversal hazard is related: if you create a node inside a visitor and that new node matches one of your visitor's keys, Babel will call your visitor on the new node too, which might create another new node, and so on forever. The defenses are:
Use exit instead of enter when your transform creates children, by exit time, children are already processed.
Call on a replacement node you just inserted if you know it shouldn't be further transformed.
Never call path.traverse with the same visitor inside that visitor's own handler.

The workflow (copy this).

1. Scaffold the project

Your plugin itself has zero runtime dependencies (the plugin file is a plain Node module). and are devDependencies because they are only needed during transformation.

2. Write the plugin

Create index.js at the package root (this is what main points to in package.json).

3. Write the test harness

Create. Use 's transformSync to feed known input strings through your plugin and assert the output matches expected strings. This is the fixture pattern: input/output pairs that make regressions immediately visible.

Install a test runner, Jest works well because is already in the dependency graph and Jest's transform pipeline is a natural fit:

Add to package.json:

4. Run tests in watch mode while you develop

Red, green, refactor. The test output shows exactly what Babel emitted versus what you expected. No guessing.

5. Verify edge cases manually

For any case that feels ambiguous, what if console is shadowed by a local variable? what if the call is used as an argument?, write a specific fixture test. Do not rely on intuition.

6. Add the plugin to a real config

Once your tests pass, install the plugin in another project:

Or use require directly in babel.config.js:

Produce the artifact.

The plugin: index.js.

The test file.

Run the suite:

All tests should be green immediately. If any fail, the Jest diff will show you exactly what was emitted versus expected, no guessing.

Extending the plugin: scope aware rename example.

To illustrate scope and binding awareness, here is a separate, self contained example, a plugin that renames every foo identifier to a unique name so it cannot collide with anything else in the file:

Notice that scope.rename is called on the Program path so it has access to the entire file's scope. Calling it on a narrower path would only rename bindings visible within that subtree, useful for intentionally scoped transforms.

Using enter vs exit: a worked comparison.

Suppose you are writing a plugin that wraps every console.log call in an guard instead of removing it. The replacement node is an IfStatement containing the original ExpressionStatement. If you visit ExpressionStatement in enter mode and replace the node, Babel descends into your new IfStatement's body, which contains another ExpressionStatement wrapping a console.log, and fires your handler again. Infinite loop.

The fix: use exit so that by the time your handler fires, children have already been processed and won't be re visited by this pass. Or, after replacing, call on the replacement path to tell Babel not to descend into it.

Pitfalls.
Mutating path.node directly instead of using path methods.

Mistake:

Problem: You bypass Babel's internal bookkeeping. The traverser has already catalogued this node's type; changing the type underneath it does not update the traversal stack, scope bindings, or code generator hints. You will get silent corruption or a crash during code generation.

Fix: Use. The path API notifies the traverser that the node was replaced, updates references, and keeps things consistent.
Visiting CallExpression instead of ExpressionStatement for removal.

Mistake:

Problem: CallExpression can appear anywhere, as a statement, as an argument, inside a ternary, as the right side of an assignment. If you blindly remove the CallExpression node from inside a VariableDeclarator, you leave behind, a syntax error.

Fix: Visit ExpressionStatement and check whether its is a console call. This limits removal to cases where the call is the entire statement, which is the only safe case.
Forgetting in tests.

Mistake:

Problem: Babel will search up the directory tree for a babel.config.js or. If your test runner happens to live inside a project that has such a file, extra transforms run silently. Your tests might pass locally and fail in CI because the project config differs.

Fix:

This locks the transform to exactly what you specified.
Checking instead of using a type guard.

Mistake:

Problem: If callee.object is not an Identifier, for example, it is a MemberExpression like window.console, then is undefined, and is false. That is actually fine for this case, but accessing on node types that do not have it is a code smell. Worse, if the node is null (which Babel sometimes produces for synthetic nodes), you get a TypeError.

Fix:

t.isIdentifier first checks the node type, then checks that every property in the second argument matches. It is null safe and self documenting.
Not guarding against a locally shadowed console.

Consider:

Your plugin as written will strip even though console here is a local mock, not the global. Whether that is correct behavior depends on your use case, but you should make the decision deliberately.

Fix if you want to be scope safe:

getBinding returns null (or undefined) if the name is not declared in any reachable scope, which means it must be a global, the real console.
Generating new identifier names with string concatenation.

Mistake:

Problem: Random suffixes are ugly, non deterministic (bad for caching and source maps), and not guaranteed unique across all identifiers in the file.

Fix:
Re traversing nodes you just created (infinite loop).

Mistake:

Problem: You replace the node with a new Identifier named foo. Babel sees a new node where the old one was and re enters the visitor for it. It matches. It replaces. Repeat forever.

Fix: Check before replacing. In this case, the fix is obvious, do not replace an identifier with itself. In general, add a guard that detects "this node was already processed" by checking some property you set, or use after replacing, or restructure to use exit.

Terms used.

Visitor pattern
A design pattern where a data structure (here, the AST) is walked by a traverser, and your code registers handlers per node type. Your code sits still; the traverser moves the data past it.

NodePath (path)
Babel's wrapper around a raw AST node that adds parent links, scope information, and the mutation API (replaceWith, remove, etc.). Always prefer path methods over direct node mutation.

@babel/types (t)
The package providing validated AST node builders  and type guard predicates.

enter / exit
The two moments at which Babel can invoke your visitor handler for a given node: enter fires before children are visited; exit fires after all children have been visited.

ExpressionStatement
An AST node that wraps a bare expression used as a statement, e.g. The expression is at. Visiting this node type (rather than CallExpression) lets you safely remove the whole statement.

MemberExpression
An AST node representing property access: object.property (non computed) or (computed). console.log is a non computed MemberExpression.

scope.getBinding(name)
Returns the Binding object for a name if it is declared in any scope reachable from the current path, or null/undefined if the name is a global.

scope.generateUidIdentifier(hint)
Returns an Identifier node whose is guaranteed unique within the current file, using hint as a readable prefix.

scope.rename(oldName, newName)
Traverses all references to oldName within the scope and renames them consistently, without touching identifiers of the same name in unrelated scopes.

idempotent transform
A transform where applying it twice produces the same output as applying it once. A desirable property for any Babel plugin to avoid compounding errors in multi pass pipelines.

re traversal hazard
The infinite loop risk that arises when a plugin creates a new node matching one of its own visitor keys, causing the visitor to fire on the new node, which creates another new node, and so on.

state
The second argument to every visitor handler. state.opts contains the plugin options object; state.file contains the current BabelFile.

configFile: false / babelrc: false
Options passed to transformSync in tests to prevent Babel from loading project level config files, ensuring the test is isolated.

fixture testing
A testing approach where you define pairs of input and expected output strings and assert that your transform converts one to the other exactly. Preferred over snapshot testing for plugin development because the expected output is explicit and reviewable.

Going deeper.

What to study next
@babel/helper plugin utils, a thin wrapper that validates your plugin signature and gives better error messages when a plugin is misconfigured. Worth adopting as a best practice for any plugin you publish.
@babel/traverse, the standalone traversal package. Reading its source makes the path API click completely; you will see exactly how replaceWith notifies the traversal queue.
Macro patterns, lets you write Babel transforms that are invoked by explicit import rather than being applied globally, which is a safer pattern for library authors.
Testing with, a community utility that makes fixture based testing even more ergonomic than raw transformSync, supporting snapshot comparison and inline fixtures.
AST Explorer (astexplorer.net), set the transform to Babel and the plugin pane to "your own plugin." You can prototype and iterate on a visitor in the browser with live AST and output panels side by side.

Bridge to rung 9, Source Maps and Debugging Transformed Code

You can now write a plugin that transforms the tree. But once Babel emits the transformed code, the line numbers no longer match your original source. A stack trace pointing to line 47 of the bundle is useless, it should point to line 12 of your original file. Rung 9 explains what source maps encode, how Babel produces them, how downstream tools compose them, and, critically, why careless node building inside plugins silently corrupts them. When you use without copying the original node's source location, you are throwing away the map information for that node. Rung 9 shows you what that looks like in a debugger and how to fix it.


Part 13. Source Maps And Debugging.

Source Maps and Debugging Transformed Code.
Keeping generated code debuggable: A source map is the contract between the code that runs and the code you wrote, without it, production debugging is archaeology.

Tier: Expert Lesson handle: Produce a build with high fidelity source maps, load it in browser devtools (or Node with maps enabled), set a breakpoint, and confirm it lands on the original source line; then deliberately break fidelity by writing a transform that drops location info and show the breakpoint drifting, explaining the mechanism in terms of the mappings field.

Intuition.

Imagine you write a novel in English, then hire a translator to produce a French edition. The translator doesn't just swap words, they restructure sentences, split paragraphs, combine clauses. Now imagine the French edition goes to press, gets a critical review, and the editor circles paragraph 7 on page 142 and says "this passage makes no sense." You need to find where that passage came from in the English original, but the translator left no margin notes.

That is exactly what happens when Babel transforms your source. The code the browser or Node runtime executes is the French edition. The error the runtime throws, is the critic's circle mark. Without anything linking the two, you are reading column 4823 of minified output trying to remember what you wrote.

A source map is the translator's margin notes. It is a structured file that says, for every character position in the generated output, "this came from line N, column M of original file F." When devtools load a source map, they can present you the original file with the breakpoint sitting exactly where you intended.

The beautiful part: source maps are optional and external. They don't change the generated code's behavior at all. The only footprint in the generated file is a single comment at the bottom, that tells the browser where to fetch the map. If you omit that comment (or your server withholds the file), the code runs identically; it just becomes harder to debug.

That optionality is also what makes source maps easy to get wrong. Babel can emit them, but every subsequent tool in the chain, a bundler, a minifier, a second Babel transform, either composes the maps correctly or silently discards them. And your own plugin code, if it builds new AST nodes carelessly, can degrade the map before Babel even writes it out.

What's Actually Happening.

The Source Map Spec.

A file is a JSON document. The fields you need to understand:

version, Always. The Source Map format has been at version 3 for a long time; treat anything else as an error.

sources, An array of paths (relative to the map file) for the original source files. A single Babel transformed file normally has exactly one entry. A bundled file has many.

sourcesContent, Optional array, parallel to sources, containing the raw text of each source file. When this is present, devtools can show you original source even if it isn't served on your server. For local dev this is convenient; for production it means shipping your entire source to anyone who opens devtools. More on this tradeoff in Pitfalls.

names, An array of original identifiers. Minifiers rename variables (userName becomes a); the map records the original names here so devtools can display them in scope panels.

mappings, This is the heart of the format and the part most people never look at directly. It is a string of Base64 VLQ encoded numbers, organized into groups separated by (semicolons represent line breaks in the generated output) and (commas separate segments on the same generated line).

VLQ Encoding in Plain English.

Each segment in mappings encodes up to five numbers:
Generated column (relative to the previous segment's column on this line, or absolute at line start)
Source file index (index into sources array, relative to previous)
Original line (relative to previous)
Original column (relative to previous)
Names index (relative to previous, optional)

Every number is encoded as Base64 VLQ, a variable length encoding where each character carries 5 bits plus a continuation flag. The relative deltas keep most numbers small, which keeps the encoding compact.

You rarely need to decode this by hand. Tools like (the npm package) and browser devtools do it for you. But understanding that mappings is a dense array of position pair records is essential, because when a mapping is missing, or points to the wrong place, that is the smoking gun when a breakpoint drifts.

How Babel Emits Source Maps.

Babel's code generator  tracks location as it emits each token. When it writes an identifier, it notes which AST node produced that token and what loc (location object) that node carries. The loc object is just referencing the original source, as parsed from the input file.

At the end of generation, Babel passes all of those position pairs through the package to produce the mappings string.

The sourceMaps option on Babel controls what happens next:

The link from generated file to map is the comment Babel appends:

For inline maps:

Devtools look for this comment. If it's absent, no map is loaded regardless of whether a file sits next to the output.

Location on AST Nodes.

Every node that produces carries a loc property and start/end byte offsets, all pointing into the original source. As transforms run, those values persist on any node that was merely visited and unchanged, the generator can emit accurate map entries for them.

The danger is synthesized nodes, nodes your plugin creates from scratch with or. Unless you explicitly copy loc from an existing node, the synthesized node has. The generator sees null and emits a segment with no source position. That segment is a hole in the map.

If the hole covers a small portion of unimportant helper code, nobody notices. If it covers an entire function body because a transform rewrote a class into a constructor function and forgot to carry the original class's loc, every breakpoint inside that function drifts to line 0 or the nearest upstream anchor, the classic "my breakpoint lands three lines above where I put it" experience.

Map Composition Across the Tool Chain.

Babel is rarely the last tool in the chain. A typical pipeline:

Map 3 says "generated column X came from bundle.js column Y." Map 2 says "bundle.js column Y came from transformed.js line L column M." Map 1 says "transformed.js line L column M came from original.ts line A column B."

To get a breakpoint that lands on, devtools must compose all three maps. The composition is: look up the position in map 3, find the intermediate position, look that up in map 2, find the next intermediate, look that up in map 1, arrive at original source.

This composition works only when each tool in the chain both consumes incoming maps and merges them into its outgoing map, rather than discarding the incoming map and mapping only to its own input. Tools differ in whether they do this correctly:
Webpack with or similar: reads Babel's maps and composes. The exact composition quality depends on the devtool setting.
Rollup: reads and composes maps from its input files by default.
esbuild: reads and composes maps; known to be fast and usually accurate.
Terser (called by webpack or Rollup for minification): accepts an input source map and produces a composed output. You must pass the input map explicitly; if you forget, Terser maps back only to its own (already minified) input.

When composition breaks, a tool discards the chain, the best you get in devtools is the intermediate representation, not original source. That is the "I can see the bundled output but not my TypeScript" failure mode.

Node.js and.

In Node.js, source maps for stack traces are opt in. Without any flags, Node prints generated code line numbers in error stacks. With (available since Node 12), Node reads source maps alongside its modules and translates stack frame positions back to original source automatically. You see instead of.

Most modern Node test runners (Jest, Vitest) enable source map support internally by default. When running a plain node script you need to pass the flag explicitly, or use a wrapper like or tsx that handles it.

The Workflow (Copy This).

Part 1: Produce a High Fidelity Build.

1. Set up the project.:

babel.config.json:

2. Install and build.

You should now have and.

3. Inspect the map.

Open. Confirm the sources array points back to your original file, and that sourcesContent is present (Babel includes it by default when sourceMaps is enabled). If you want to omit sourcesContent for a leaner map, add, but then original source must be served separately for devtools to show it.

4. Verify the link.

Open and confirm the last line reads:

5. Test in Node with source maps enabled.

Add a deliberate error to, say, call an undefined function, rebuild, then run:

The stack trace should cite and the original line number. If it cites, the map is not being found or read, check that the file is in the same directory as the file and that the sourceMappingURL comment is present.

6. Test in browser devtools (optional but recommended).

Serve the directory with any static server, open the browser, open devtools Sources panel. You should see listed under the sources tree (devtools fetches and displays the original via the map). Set a breakpoint there, reload, the breakpoint should pause on the original line.

Part 2: Deliberately Break Fidelity.

This is the diagnostic half of the lesson. You will write a trivial Babel plugin that synthesizes a new node without carrying location info, watch the map degrade, and then fix it.

7. Create a plugin that wraps every string literal in a call.:

Add it to babel.config.json:

Rebuild and open. Look at the mappings field, you will see gaps (fewer segments) around positions that correspond to the wrapped call expressions. In devtools, breakpoints set inside string heavy expressions will land on wrong lines or jump to the nearest anchored statement.

8. Fix fidelity by inheriting location.

Rebuild. The mappings field now has segments for the call expressions, and breakpoints stabilize.

The canonical way to do this in plugins is, which copies loc, start, end, and extra in one call:

Part 3: Compose Maps Across Tools.

9. Add a bundler step.

Install webpack minimally:

webpack.config.js:

Open. The sources array should reference, not, if composition worked. If it references, webpack read Babel's map but did not fully compose it; try (full, separate map) rather than which loses column information and breaks composition fidelity.

Produce the Artifact.

By the end of this lesson you should have produced, a valid Source Map v3 file with accurate mappings from Babel's output back to, verifiable by opening in browser devtools and confirming breakpoints land on original lines., two versions: one that synthesizes nodes without loc (demonstrating drift) and one that uses t.inherits (demonstrating recovery). The difference should be visible by diffing the mappings strings in two separate builds., a composed map where sources resolves all the way back to, not to the intermediate output.

A readable summary of your decoded with the npm package:

Run this, confirm the output makes sense against your source file, and paste the result as a comment at the top of. That is your proof of fidelity artifact.

Pitfalls.

Pitfall 1: sourcesContent Ships Your Source to Everyone.

Symptom: Open devtools on your production site and see your full TypeScript/ES2025 source in the Sources panel, including comments, internal variable names, business logic.

Cause: sourcesContent embeds the raw text of every original file in the map. Any visitor to your site who opens devtools can read it.

Fix: Two strategies. First, simply omit sourcesContent (configure your toolchain to exclude it) and serve files only from internal networks or on demand via an error tracking service like Sentry. Second, set your CDN or server to return on requests in production, the browser only fetches the map if it can find the sourceMappingURL comment AND successfully fetch the URL. The comment is harmless if the map isn't served.

The sourcesContent free approach means devtools shows the sources list but displays "Source not available" for files it can't fetch. Error tracking services solve this by accepting map uploads at deploy time, storing them securely, and using them server side to symbolicate stack traces without ever serving maps to browsers.

Pitfall 2: The Map File Is Served But Ignored.

Symptom: exists. Devtools says "Source map detected" but breakpoints still land in generated code.

Cause (a): The sourceMappingURL comment at the bottom of has a wrong relative path. If Babel's puts the file one level deeper than expected, the relative path in the comment points nowhere.

Fix: Check the comment manually. It should be a path relative to the generated file's location, pointing to the file. Adjust Babel's sourceRoot config or use an absolute URL if your setup is unusual.

Cause (b): Your server sets incorrectly for files (e.g., serving them as ). Some browsers reject maps with wrong MIME types.

Fix: Ensure your server maps extensions to.

Cause (c): The map is for the wrong output. You edited source, rebuilt only partially, and the file is stale relative to the file. Line counts differ and devtools detects the mismatch.

Fix: Clean builds. In a Makefile or npm script.

Pitfall 3: Breakpoints Drift After the Plugin Transform.

Symptom: You add a Babel plugin. Breakpoints that used to work now land one or several lines away from where you set them.

Cause: Your plugin (or a plugin in a preset you added) synthesizes AST nodes without inheriting loc from the original node. The generated code for those nodes has no source mapping, so the nearest upstream mapped node becomes the anchor for everything until the next mapped node.

Fix: Audit every or call in your plugin. For any node that replaces an existing node, call or manually set. For helper nodes that have no meaningful original position (e.g., a runtime import you are injecting), it is acceptable to leave loc null, they are usually at the top of the file where they cause minimal drift.

A quick diagnostic: compare mappings string length before and after adding the plugin. A significant shortening means you lost segments, the plugin is discarding location info.

Pitfall 4: Composition Breaks at the Minifier Step.

Symptom: Maps work fine through webpack but break after Terser minification. Devtools shows minified variable names and wrong line numbers, even though a file exists.

Cause: Terser was invoked without the input source map, so it generated a new map from its own input (the bundled but unminified code) instead of composing with the existing map.

Fix: When invoking Terser programmatically, pass. When using Terser via webpack, set in webpack config (not variants) and ensure TerserPlugin is configured with. The exact option names vary by plugin version, consult the current docs.

Pitfall 5: inline Maps in Production.

Symptom: Build time is fast, map is always "attached," but your JavaScript file is enormous.

Cause: embeds the entire map as a base64 URI in every output file. For a large codebase, the map can easily be larger than the code itself.

Fix: Use (separate files) for all environments. Use only if you have a specific reason, e.g., a Jest transform where the file is consumed in memory and a separate file would complicate the setup. Never use in production; it wastes bytes for no benefit.

Pitfall 6: Node Stack Traces Still Show Generated Lines.

Symptom: You are running Node in production with maps available, but error monitoring shows generated code positions.

Cause: was not passed to the Node process, or the process is running an older Node version (pre 12) that doesn't support the flag.

Fix: Add to whatever invokes Node (your, your pm2 config, your systemd service file). Alternatively, install the npm package and call at the very top of your entry point, this works on older Node versions via a monkey patch to Error.prepareStackTrace.

Terms Used.

Source Map (v3), A JSON file that encodes, for every position in generated output, the corresponding position in the original source. Version 3 is the current standard.

mappings, The dense, Base64 VLQ encoded string inside a source map that stores all position pair records. Semicolons delimit generated lines; commas delimit segments within a line.

VLQ (Variable Length Quantity), An encoding scheme that represents integers of arbitrary size using a small number of characters. Source maps use Base64 VLQ to keep the mappings field compact.

Segment, One unit within mappings, encoding up to five relative numbers: generated column, source index, original line, original column, names index.

sourcesContent, Optional field in a source map that embeds the raw text of every original file, allowing devtools to show source without a network fetch. A security/privacy consideration in production.

sourceMappingURL, The comment  at the bottom of a generated file that tells devtools where to find the source map.

sourceMaps option, Babel configuration controlling map emission: false, true (separate file), or.

Map composition, The process of chaining multiple source maps from successive tools (Babel becomes bundler becomes minifier) so the final map points back to the original source, not an intermediate.

Synthesized node, An AST node created in a plugin using factory functions, not parsed from source. Synthesized nodes have by default and produce unmapped segments in the output., A helper that copies location metadata (loc, start, end) from one node to another, preserving source mapping fidelity., A Node.js runtime flag (available since Node 12) that causes Node to read source maps and translate stack frame positions before printing., An npm package that polyfills source map aware stack traces for older Node versions by patching Error.prepareStackTrace.

SourceMapConsumer, The main class in the npm package, used to programmatically query a map: given a generated position, return the original position (and vice versa with generatedPositionFor).

sourceRoot, A field in the map (and a Babel config option) that prepends a path to every entry in sources, useful when you want to express sources relative to a project root rather than the map file.

Going Deeper.

Decode a Map Yourself.

Install the package and write a small script that loads your generated map and calls. Print every mapping. You will see exactly how many source positions are covered, and where the holes are. This is the single most effective debugging tool for "why does my breakpoint drift."

Audit a Plugin's Location Hygiene.

After writing any non trivial Babel plugin, run your build with and without the plugin, then diff the mappings string lengths. A shortening proportional to what your plugin touches is acceptable. A massive shortening is a signal to audit every call for missing t.inherits calls.

Sentry and Server Side Symbolication.

For production applications that can't serve maps publicly, study how Sentry's source map upload workflow operates. You push maps to Sentry at deploy time; when an error arrives, Sentry's servers look up the map and translate the stack trace before displaying it. This is the standard pattern for keeping source maps private while maintaining debuggable production error reports. The Sentry docs walk through the webpack plugin and the CLI upload tool.

The devtool Matrix in Webpack.

Webpack exposes a devtool option with over a dozen possible values (, etc.). Each trades build speed against map quality and composition fidelity. Read the webpack devtool documentation table in full, it will clarify why is fastest for dev (no real map, just eval with URLs) but useless for production symbolication, and why only produces a fully composable separate file map.

Bridge to Rung 10.

You have now seen Babel from the inside out: what it transforms, how it transforms it, how to extend it with plugins, and how to keep the output debuggable through source maps. The one question left is architectural: when should you use Babel at all, versus swc, esbuild, or pure tsc? Rung 10 treats Babel as one component in a larger toolchain decision, giving you the axes to evaluate, speed, plugin ecosystem, type awareness, maintenance burden, and the criteria to decide when Babel earns its place and when a lighter tool is the right call.


Part 14. Babel Vs Swc Esbuild Tsc Toolchain Architecture.

Babel vs swc / esbuild / tsc: Toolchain Architecture Decisions.
Right size your compiler stack: No single tool does everything well, the expert move is composing them deliberately.

Tier: Master Lesson handle: Write a decision record for a realistic codebase that picks a compile/type check strategy across Babel, swc or esbuild, and tsc, justifying each tool's role on the speed/ecosystem/type safety/customizability axes, naming the specific Babel plugins (if any) that would block a clean migration, and stating what you'd verify before committing.

Intuition.

Think of building a house. You do not hire one contractor who does foundations, framing, plumbing, and electrical equally well. You hire specialists: a foundation crew, a framer, a plumber, an electrician. The architect's job is to compose them correctly, making sure the framer does not start before the foundation is poured, and that the plumber and electrician do not fight over the same wall cavity.

A modern JavaScript/TypeScript toolchain works the same way. You have at least four distinct jobs that need doing:
Transform syntax, turn JSX, TypeScript syntax, optional chaining, decorators, and so on into something older environments can execute.
Check types, statically verify that every value is used consistently according to its declared type.
Bundle, resolve module graphs, tree shake dead code, and produce one (or a few) output files the browser or Node can load.
Emit declarations, produce files so downstream consumers get type information.

Babel is the specialist for job 1, and it is a very deep specialist, with a plugin ecosystem built over many years. TypeScript's compiler (tsc) is the specialist for jobs 2 and 4. esbuild and swc are newer entrants that can do job 1 (and job 3 for esbuild) at dramatically higher throughput, but with narrower plugin stories and, historically, subtler behavioral gaps on edge cases.

The architect's job, your job, at this tier, is to wire these specialists together into a pipeline that is fast, correct, safe, and maintainable. The failure mode is not picking the wrong tool; it is picking tools by tribal preference ("Babel is old, swc is fast, done") rather than on explicit axes.

What's Actually Happening.

The Four Axes.

Every toolchain decision lives on four axes. Write them on the whiteboard before you open a browser tab.

Speed refers to wall clock time to transform (or type check, or bundle) your source. Speed matters most in two places: developer inner loops (save to reload latency), and CI wall time. Babel is written in JavaScript and runs on Node; each file goes through a full parse transform generate cycle in JS. swc is written in Rust; esbuild is written in Go. Both native tools typically transform an order of magnitude faster than Babel on the same machine, the gap is largest on cold starts and large codebases. Check current benchmarks for your actual file counts; do not rely on numbers from a blog post written two years ago.

Ecosystem refers to the breadth and maturity of plugins, presets, macros, and integrations already written for a tool. Babel's ecosystem is the oldest and deepest. If you use, custom AST codemods baked into your build, or a legacy preset that encodes assumptions about your output format, that depth is a hard dependency. swc has a growing plugin story (via Wasm), but plugin parity with Babel is incomplete. esbuild's plugin API is intentionally minimal, it is designed for bundling, not fine grained AST transforms. Verify current plugin support before assuming parity.

Type safety refers to whether the tool actually type checks your code. This is the axis that trips most people up. Babel does not type check, it strips TypeScript syntax and moves on. swc does not type check. esbuild does not type check. Only tsc type checks. This means that in any multi tool chain, tsc must appear somewhere, or your TypeScript is decoration: it looks typed in the editor but nothing enforces it at build time. The common pattern is in CI (or as a parallel step in your build script) while a faster tool handles actual emit.

Customizability refers to how deeply you can reach into the transform process and change its behavior for your codebase's specific needs. Babel's visitor pattern plugin API (covered in L8) gives you full AST access with scope, binding, and path utilities. You can write a plugin that rewrites how your design system's component macros compile, or strips all test only imports, or inlines environment variables in a structured way. swc's Wasm plugin API reaches similar AST level power but requires Rust knowledge and the interface is less mature. esbuild exposes a transform/load plugin API but does not hand you an AST, you get text in, text out, which is far less expressive. If your build relies on custom AST level transforms, that is a hard dependency on Babel (or swc with a Rust plugin).

The Three Tools, Honestly.

Babel is the most expressive transformer. It is slower than native tools and has startup overhead in CI, but it is the only JavaScript accessible, mature, AST level transform pipeline. It does not bundle, does not type check, and does not produce files. Its strength is the huge ecosystem of battle tested plugins and the ability to write custom transforms in TypeScript/JavaScript without learning Rust or Go.

swc is a Rust based transform and bundler. Its package can be dropped into many Babel like positions (Jest via, webpack via, Next.js uses it internally). It supports most of the common transforms, JSX, TypeScript stripping, most preset env targets, decorators, at native speed. Its plugin story is growing but not fully Babel equivalent. Behavioral parity gaps exist for decorators (especially legacy decorator semantics), in TypeScript, some namespace edge cases, and plugins that have no swc equivalent. Verify parity against your specific plugin list before migrating.

esbuild is a Go based bundler that also transforms. It is extraordinarily fast and handles TypeScript syntax stripping and JSX out of the box. Its focus is bundling: module resolution, tree shaking, code splitting, and fast output. It is not designed for fine grained AST transforms, you cannot write a plugin that, say, renames all JSX element types matching a pattern. It does not respect all TypeScript features (no across files, limited decorator support). It shines as the underlying transform engine for dev servers (Vite, for example, uses it for dependency pre bundling) and for fast production builds when you do not need Babel level customization.

tsc is the TypeScript compiler. It is the only tool in this space that actually type checks your code and the only one that can produce declaration files. It is also the slowest at emit, its parser and checker are written in TypeScript running on Node. The key insight: you do not have to use tsc to emit JavaScript. You can use purely for type checking while another tool handles emit. This is the standard modern pattern: faster tool emits, tsc guards.

The Common Compositions.

Pattern A: Babel + tsc (classic)

This is the oldest viable multi tool pattern. You get Babel's full plugin ecosystem. Type checking is a separate step. Build times depend on your Babel pipeline size, tolerable for most codebases, sluggish for very large ones.

Pattern B: swc/esbuild + tsc (modern speed first)

Much faster emit. Type checking is still solid. The cost: you lose Babel's plugin ecosystem. Before adopting this pattern, you must enumerate every Babel plugin you use and verify each one has a supported equivalent in swc/esbuild or is simply not needed.

Pattern C: Hybrid (Babel where needed, fast tool elsewhere)

This is actually a reasonable intermediate state during migrations or when your production build needs Babel plugins but your dev loop is suffering. The risk is behavioral divergence between dev and prod, if swc and Babel disagree on how a transform works, you get bugs that only appear in production.

Pattern D: tsc emit (library publishing)

For libraries that publish to npm and need consumers to get full type information, tsc emit is often the right call, it handles generation correctly and the slower build time is acceptable (libraries build once, not on every dev save). You can pair with esbuild for a faster bundled output if needed.

What Would Block a Migration Off Babel.

This is the core architectural question. Before you can migrate a Babel codebase to swc or esbuild, you must audit your plugin list. The blockers fall into three categories:

Category 1: No equivalent exists in the target tool.
Examples: (compile time macro expansion), custom in house plugins written as Babel visitors, (import path rewriting with regex), (alias based import resolution beyond what bundlers natively support), various styled components or emotion plugins that do AST level class name injection. If your build depends on these, you cannot cleanly migrate to esbuild. swc may have partial equivalents, verify.

Category 2: Behavioral parity gaps.
TypeScript decorators are the classic example. The TypeScript decorator spec changed substantially (legacy vs. stage 3 decorators), and different tools implement different semantics. If your codebase uses legacy decorators with metadata reflection (, Angular style, NestJS style), you must verify that swc or esbuild produces identical runtime behavior, do not assume. inlining across file boundaries is another gap; TypeScript's is a cross file compile time feature that esbuild explicitly does not support across module boundaries. If your codebase uses in shared types, this blocks esbuild (you can work around it by using regular enum or isolating usage, but this requires code changes).

Category 3: Configuration surface you depend on.
If you have a Babel config that threads through Webpack, Jest, Storybook, and a custom script, each of those integration points needs a verified equivalent in the new tool. swc integrations exist for most major tools but check version support and known issues before committing.

The architectural decision path this lesson walks through: plugin dependency and speed decide the emitter; type safety always routes through tsc separately.

The Workflow (Copy This).

This is a decision record workflow. Run through it when adopting a new project, migrating an existing one, or reviewing a colleague's toolchain proposal.

Step 1: Enumerate your Babel plugin list.
Open your, babel.config.js, or wherever your config lives. List every plugin and preset, including those pulled in transitively by preset env. You cannot evaluate migration risk without this list.

Step 2: Classify each plugin by migration risk.
For each plugin, answer: does swc support it natively? Does esbuild? Is there a workaround? Is there no equivalent? Build a table:

Step 3: Decide your type check posture.
Regardless of which emit tool you choose, you need a tsc step. Decide: will it run in CI only, or also as a local pre commit hook? Will it run on every file or use project references for incremental checks? Document this explicitly.

Step 4: Run a pilot on a contained subtree.
Do not migrate your entire build at once. Pick a package (in a monorepo) or a directory (in a single repo) and wire the new tool in parallel with Babel. Run both. Diff the outputs. Look for:
Different class field initialization order
Different decorator metadata
Different async/generator output (if you're targeting old environments)
Different source map offsets (relevant for error tracking)

Step 5: Run your test suite against the new tool's output.
This is non negotiable. Unit tests will catch most behavioral divergence. Pay extra attention to:
Tests for code that uses decorators
Tests for code that imports values
Tests that inspect emitted class shapes
Integration tests that rely on specific stack trace formats

Step 6: Measure the actual speed delta in your environment.
Do not trust benchmarks from other projects. Run your build with each tool on your actual codebase on your actual hardware. Measure cold start and warm (incremental) times. If the speedup is small (say, under 30%), that changes the cost benefit calculus for a migration that requires code changes.

Step 7: Write the decision record.
Document what you chose, why, what you gave up, and what would cause you to revisit the decision. This is the artifact produced by this lesson.

Produce the Artifact.

Below is a decision record template. Fill it in for a real or realistic codebase. The worked example that follows shows a completed version.

Template.

Worked Example: A TypeScript React Application.

Imagine a mid sized TypeScript React application: a single repository, roughly 400 source files, targeting modern browsers (last 2 versions of Chrome, Firefox, Safari, Edge), with a Jest test suite, Storybook, and a custom Babel plugin that strips attributes from JSX in production builds.

Pitfalls.

Pitfall 1: Assuming swc/esbuild are drop in replacements.
The marketing is that you "just swap" the transform tool. In practice, behavioral gaps exist, especially around decorators, async generator edge cases, and how class properties are initialized relative to super calls. Always run your test suite against the new tool's output before declaring success. Do not assume correctness; verify it.

Fix: Treat the migration as a behavioral correctness audit, not a config swap. Build the audit table (Step 2 above) before writing a line of config.

Pitfall 2: Removing tsc from the pipeline because "the new tool handles TypeScript."
swc and esbuild handle TypeScript syntax, they strip it. They do not type check it. Removing from CI means your TypeScript types are checked nowhere. You will ship type errors to production.

Fix: Make a non negotiable CI gate, regardless of which emit tool you use. Add it as a parallel step to keep it from blocking your build time.

Pitfall 3: Benchmarking on a toy project.
A hundred file codebase transforms quickly with any tool. The performance difference between Babel and swc may be under 200ms, irrelevant. On ten thousand files with complex presets, the difference is many seconds per build. Conversely, if you have a 50 file utility library, the migration cost may exceed years of accumulated time savings.

Fix: Benchmark on your actual codebase before committing. If the speedup does not justify the migration cost plus ongoing dual pipeline maintenance, stay on Babel.

Pitfall 4: Running different tools in dev and prod without verifying behavioral parity.
The hybrid pattern (swc in dev, Babel in prod, or vice versa) is a legitimate strategy, but it creates a surface area where bugs can hide. If Babel and swc disagree on how a specific transform works, you get failures that only appear after deployment.

Fix: If you use a hybrid, define an explicit parity test. Run your integration test suite against both pipelines in CI, not just in local dev.

Pitfall 5: Treating "Babel is slow" as automatically true for your case.
Babel's performance has improved substantially over its history, and much of the perceived slowness is in specific configurations (large preset env target lists, many sequential plugins, no caching). 's lack of caching, or a mis configured Jest transform that recompiles the same file multiple times, may be the actual bottleneck.

Fix: Profile before migrating. Run Babel with BABEL SHOW CONFIG FOR and a proper cache configuration. If the bottleneck is a specific plugin rather than Babel itself, fix that plugin's configuration first.

Pitfall 6: Forgetting about Jest.
Your application build and your test transform are often separate pipelines. You might switch your application to swc loader or esbuild while your Jest configuration still runs Babel via. This can cause subtle divergence, or the opposite: you switch Jest to but keep Babel in the app build, and now your application has a bug that your tests (running through swc) don't catch because swc handles the edge case differently.

Fix: Treat your Jest transform as a first class part of the toolchain audit. Decide deliberately whether it should match your application pipeline and document why.

Pitfall 7: Migrating without a rollback plan.
Toolchain migrations can uncover subtle correctness issues weeks after deployment, in code paths that tests don't cover, or edge cases that only appear under production data patterns.

Fix: Keep your old Babel configuration in version control (even if disabled) and document how to re enable it. Keep the migration behind a feature branch that can be reverted cleanly.

Terms Used.

Behavioral parity, The property of two tools producing outputs that, when executed, behave identically for all inputs. A necessary (but not sufficient) condition for treating one tool as a drop in replacement for another., A TypeScript compiler invocation that performs full type checking but writes no output files. Used to add type safety gates to pipelines where another tool handles emit.

swc, Speedy Web Compiler. A Rust based JavaScript/TypeScript transform tool (and bundler via and related packages) that aims for Babel behavioral compatibility at native code speed.

esbuild, A Go based JavaScript/TypeScript bundler and transformer. Prioritizes extreme throughput and intentionally minimal plugin API. Does not support fine grained AST level transforms.

Declaration file, A TypeScript file containing only type information (no runtime code). Published alongside library output so consumers get editor and compiler type information. Only tsc produces these correctly from source., A TypeScript feature that inlines enum member values at compile time. Requires cross file analysis that esbuild (and Babel) do not perform, making a known portability hazard across tools.

Legacy decorators, The pre stage 3 TypeScript decorator semantics, enabled by in tsconfig.json. Widely used in Angular, NestJS, and MobX. Different from the stage 3 decorator spec that modern tools may implement instead; parity must be verified per tool.

HMR (Hot Module Replacement), A dev server feature that pushes module updates to the browser without a full page reload. Transform latency is a direct input to HMR latency.

Decision record, A lightweight architectural document that captures a toolchain or architectural choice, the context that drove it, the alternatives considered, and the conditions that would cause it to be revisited. Also called an Architecture Decision Record (ADR).

Hybrid pipeline, A configuration where different tools handle the same logical transform job in different contexts (dev vs. prod, app vs. tests). Faster inner loops at the cost of divergence risk.

Plugin parity, The completeness with which a target tool (e.g., swc) can replicate the behavior of every Babel plugin in a given configuration. A migration is only as clean as its plugin parity.

Going Deeper.

This lesson completes the guide by situating Babel in a larger architectural landscape. To deepen your toolchain fluency:

Understand how your bundler interacts with your transformer. Webpack, Rollup, Vite, and Turbopack all have their own opinions about how transforms are wired in. Reading the webpack loader resolution docs, or Vite's plugin pipeline docs, will clarify where your Babel (or swc) config actually takes effect.

Study the TypeScript project references system (, in tsconfig.json). For large monorepos, project references let run incrementally, only checking files that changed since the last run. This closes the performance gap between tsc and faster tools for the type check step.

Read the swc compatibility page and the esbuild FAQ regarding TypeScript support. Both tools document their known deviations from TypeScript compiler behavior. These pages are the ground truth for your plugin parity audit; your training data is not.

Write an ADR for a real decision you have made or are making. The template in this lesson is deliberately lightweight. The value is in the habit of forcing explicit justification, on paper, not in a Slack thread that disappears.

Revisit L8 (Writing a Plugin) through the lens of migration cost. Every custom plugin you write is a soft lock in to Babel. That is sometimes the right call, but now you can make it knowingly, and you can evaluate whether the transform logic could live somewhere else (a build script, a bundler plugin, a lint rule) if you ever need to move off Babel.

The through line from L1 to L10 is the same idea at increasing resolution: Babel reads code and writes code, and understanding exactly what it does, and does not do, at each level of the stack lets you compose tools with precision rather than superstition. That precision is the mark of the architect.


Part 15. Debug.

Babel: Debugging at Staff Level.
How the JavaScript compile layer actually fails, the order you investigate in, and when a staff engineer stops root causing and stabilizes the build instead.

Debugging Babel is unlike debugging application code in one decisive way: the bug is usually silent. Babel rarely throws. It happily emits syntactically valid JavaScript that is subtly wrong, a missing polyfill, a mangled this, a helper that patches the wrong global, and the failure surfaces three tools downstream, in the browser, in a stack trace that points nowhere useful. So the discipline here is not "read the error message." It's "know the characteristic failure shapes, and know the order to rule them out." This page assumes the vocabulary from the concepts ladder and the instruments from tools.

How this layer fails.

The compile layer has its own taxonomy of failure. These are the shapes you learn to recognize on sight, because each points at a different phase and a different fix.
Silent polyfill gaps. The syntax compiled fine but a built in (Promise, Array.prototype.flat, Object.fromEntries) was never injected. Nothing errors at build time. The code throws on an old engine, and only on that engine, so it passes every test on your modern laptop. This is the single most common Babel caused production incident, and it comes straight from the syntax/runtime split: Babel transforms syntax, supplies built ins, and if useBuiltIns or the corejs version is wrong the second half silently doesn't happen.
Config resolution misses. Your transform is correct but never ran on the file in question, because the config that applies to that file isn't the config you edited. babel.config.json is project global; is package local; overrides, ignore, and only gate further. In a monorepo this is the dominant failure, especially for files under node modules or a sibling package that your config never reaches.
Ordering bugs. Two transforms both work in isolation but produce wrong output together, because one needed to see the other's output and didn't. Plugins run before presets; plugins run first to last; presets run last to first. Anyone who assumes uniform top to bottom order eventually ships a build where a plugin transformed already transformed nodes, or missed nodes a later plugin would have created.
Version skew failures. and a preset/plugin disagree about the AST node spec or the options shape, or the installed doesn't match the pinned corejs config version. Symptoms range from cryptic parse errors to, worse, silent injection gaps that no error surfaces.
Source map corruption. The output runs correctly but is undebuggable: breakpoints drift, stack traces point at the wrong line. A plugin built replacement nodes without copying loc, or a downstream stage (bundler, minifier) broke the map composition chain. The code is fine; the map lies.
Type erasure surprises. Something that relied on type information didn't lower correctly, because erases types without understanding them. inlining, legacy namespace/module constructs, and certain decorator forms are the usual casualties, they compile without complaint into code that behaves wrong, because Babel had no types to do the job properly.
Infinite loop transforms. A plugin replaces a node with another node of the same type it visits, Babel re visits the replacement, and traversal never terminates. This one does announce itself, as a hung build or a stack overflow, but the cause (a visitor that isn't idempotent) is non obvious until you've seen it once.

The triage sequence.

The first fifteen minutes decide whether this is a two minute fix or a two hour dig. The order below is deliberate, each step rules out an entire failure class before you spend effort on the next, cheapest and most common first.
First: is this even a Babel bug? Before anything, establish that the compile layer is the culprit and not the bundler, the runtime, or the application logic. Reproduce the misbehaving output in the Babel REPL or via transformSync with the same input. If Babel's output in isolation is correct, the bug is downstream, stop debugging Babel. This step exists first because the most expensive mistake is debugging the wrong layer, and Babel sits early enough in the toolchain that its output passes through several other tools before a human sees the symptom.
Second: did your config actually apply? Before you suspect the transform, confirm it ran. Dump the applied config and plugin order for the specific failing file (the config resolution debugger from the tools page). This is second because it's cheap and because config resolution misses masquerade convincingly as transform bugs, you'll "fix" a visitor for an hour before realizing it never executed. If the plugin isn't in the applied list, you have a resolution boundary problem, and no amount of visitor editing will help.
Third: are your targets what you think? Run your query through the browserslist CLI. Wrong targets are the root cause behind most "why is this transform/polyfill here (or missing)" questions, and they poison everything downstream. This is third because it's a single command and because target resolution silently governs which transforms and polyfills even considers.
Fourth, and only now: the transform itself. Having ruled out wrong layer, wrong config, and wrong targets, you're finally justified in opening AST Explorer and inspecting node shapes and visitor logic. This is deliberately last of the four because it's the most expensive to investigate and the least likely to be the actual cause despite being where everyone's instinct sends them first.

The reason for this exact order: each step is cheaper than the one after it, and each rules out a failure class that would otherwise waste the effort of every subsequent step. Skipping to step four, the instinct, is how a config resolution miss becomes an afternoon.

Localizing the fault.

Once you know it's a Babel bug, the game is cutting the search space in half. This layer offers unusually clean bisection handles.

Bisect the plugin list. If a build misbehaves and you have N plugins/presets, don't reason about which one, halve them. Run with the first half of the plugin array, then the second. The failure follows one half; recurse into it. Because transformSync takes an explicit plugins array, you can do this mechanically without touching config files. This turns "which of twelve plugins broke it" into four runs, not twelve.

Bisect the input. Reduce the source to the smallest snippet that still reproduces. Delete half the file, re run; keep the half that still fails. A ten line repro in the REPL is worth more than a 2,000 line app, because it eliminates every confounding interaction and produces a shareable URL. This is the single most valuable habit in Babel debugging, most "impossible" bugs collapse the moment they're reduced.

Bisect the pipeline stages. For a source map or "correct in REPL broken in build" bug, the suspects are ordered stages: Babel becomes bundler becomes minifier. Check the output of each stage in turn. Does Babel's own output run correctly? Does its map point right before the bundler touches it? You're looking for the stage where the artifact goes from good to bad. Because the stages are sequential and each emits an inspectable artifact, this is a clean binary search across the toolchain.

Bisect by version. For a bug that appeared after a dependency bump, the search space is the version range. Pin and each preset/plugin back to the last known good set, confirm the bug vanishes, then move them forward one at a time (or bisect the range) until it returns. Version skew between and a preset is a common culprit that this flushes out fast.

The unifying idea: every axis of a Babel build, plugins, input, pipeline stages, versions, is independently bisectable. Pick the axis the symptom implicates and halve it. You almost never need to reason your way to the cause; you can bisect your way there faster.

The hard bugs.

Every domain has its nightmare bugs, the ones that eat days. Here are Babel's classics and how a staff engineer corners each.

The environment dependent polyfill gap (the "works on my machine" heisenbug). Code passes every test and every local run, then throws on a subset of production traffic, specifically the users on old engines. The bug is invisible to you because your engine already has the built in. Cornering it: stop testing on your modern runtime. Reproduce against the actual oldest target (a real old browser, a matching engine, or your target's lowest Node version). Then audit useBuiltIns and confirm the corejs config version matches the installed package exactly, the concepts ladder is explicit that this mismatch causes silent injection gaps. The fix is usually target/useBuiltIns/corejs alignment, but you'll never see it until you run on the engine that lacks the built in.

The ordering heisenbug. Two plugins that each pass their own tests produce wrong output together, and the wrongness moves or vanishes when you reorder unrelated plugins, because you've accidentally changed whether one sees the other's output. Cornering it: reproduce in the REPL with only the two suspect plugins (the tool has no caching, so order is the only variable), then apply the ordering rules deliberately, plugins before presets, first to last within plugins, last to first within presets. Make the ordering dependency explicit and documented rather than incidentally correct, because an incidentally correct order breaks the next time someone adds a plugin.

The non idempotent transform (the infinite loop / re visit bug). A plugin replaces a node with a new node of a type its own visitor matches. Babel re enters, replaces again, and traversal hangs or overflows the stack. Cornering it: recognize that any replaceWith producing a same type node is suspect. The fix is a guard, mark replaced nodes (a symbol/flag Babel won't re process, or a shape check) so the visitor recognizes its own output and skips it. Staff move: write the idempotency test first, run the transform twice and assert the output is stable, so re visit bugs surface in CI, not in a hung dev build.

The lying source map. The code runs perfectly but is undebuggable, breakpoints one function off, stack traces at phantom lines. Cornering it: first localize which stage corrupted the map (bisect the pipeline). If it's Babel's own map, the cause is almost always a plugin that built replacement nodes without copying loc/start/end from the originals, inspect the raw mappings grid for zeroed entries and trace them to the transform that created those nodes. The fix is preserving location metadata on generated nodes. If it's a downstream stage, the map composition chain is broken and you chase the consuming stage instead.

The type erasure trap. A TypeScript feature compiles without error but behaves wrong at runtime, because Babel erased types it needed to lower correctly, that didn't inline, a namespace that didn't resolve, a decorator lowered under the wrong semantics. Cornering it: the tell is that tsc and Babel disagree, or that is clean but runtime is wrong. Reproduce the construct in isolation, check it against the known type information dependent features, and either avoid the construct or move that specific compilation to tsc. The staff framing: Babel does type erasure, not type checking, so any bug rooted in "Babel needed to know a type" is a category error to hand to Babel at all.

False trails.

Some symptoms in this layer reliably point people at the wrong cause. Knowing them saves the wasted afternoon.
"The transform is broken", when the transform never ran. The most seductive false trail. A missing transformation looks like a buggy visitor, so people debug the visitor. The real cause is usually config resolution (wrong config applied to that file) or an ignore/overrides gate. Always confirm the plugin actually applied (triage step two) before touching its logic.
"Babel emitted broken code", when Babel emitted fine and a later stage broke it. Babel sits early; its correct output passes through a bundler and minifier before you see the symptom. People blame the first tool in the chain by reflex. Reproduce Babel's isolated output first, if it's correct, the bug is downstream and every minute spent on Babel is wasted.
"It's a polyfill problem", when it's a targets problem. A missing or extra polyfill looks like a /useBuiltIns bug, so people tune polyfill config. But derives polyfills from targets, if the browserslist query resolves to a browser set you didn't intend, the polyfill behavior is a symptom, and fixing it at the polyfill layer just papers over a wrong target. Resolve the query first.
"The source map is wrong, so Babel's map is wrong", when a downstream stage corrupted it. Map drift gets blamed on Babel, but in a multi stage build the corruption is often in composition, the bundler or minifier failed to consume and re emit correctly. Babel's own map may be perfect. Bisect the pipeline before you touch a Babel plugin.
"A version bump broke the build", when the bump only revealed a latent config bug. A dependency update surfaces the symptom, so the update takes the blame and the instinct is to roll back and stop. But the bump often just exposed an ordering assumption or a corejs mismatch that was always fragile. Roll back to stabilize, yes, but root cause the underlying config fragility, or the next bump breaks it again.

When to stop debugging.

A staff engineer knows that root causing and stabilizing are two different jobs, and that in an incident stabilizing comes first. The compile layer makes this call cleaner than most, because it has a fast, low risk stabilization lever.

Rollback / re pin is almost always the right first move. If a build regression is live, bad output shipping, or the build failing in CI and blocking everyone, you re pin, the presets, the plugins, and / back to the last known good set and restore the build before you understand the bug. The compile layer is unusually forgiving here: the versions are just package pins, rollback is a lockfile change, and known good is a git tagged state away. There is no data to migrate, no state to reconcile. That low blast radius is exactly why you should take the stabilization first and root cause after, the cost of staying broken while you investigate is far higher than the cost of reverting.

Stop root causing when the marginal minute stops paying. If you've bisected to a stage and the fix is non obvious, and a rollback restores service, take the rollback. Root cause the pinned back state offline, on your own clock, with a real repro, not with the whole team blocked and the pressure distorting your judgment. The concepts ladder's migration lesson (L10) is explicit that behavioral parity gaps between compilers need explicit verification, that verification is deliberate offline work, not something you rush under an incident.

Preserve evidence while you stabilize. Rolling back must not erase the crime scene. Before you revert: capture the failing generated output (or its hash), the exact version set that produced it, the browserslist resolution, and the config debug dump of applied plugins for the failing file. These are the tools page rent payers doing their job, if you wired up a diffable build output artifact and a config debug script in advance, the evidence is already captured and rollback costs you nothing. Save the minimal REPL repro URL too; it's the artifact you'll actually debug against later. The discipline: stabilize the build, but freeze the evidence first, so the post incident root cause has something real to work from instead of a memory of what the broken build "sort of did."

See also.
Tools, the instrument panel these investigations run on
Concepts ladder, the underlying model of the compile pipeline
Related lessons: L06: polyfills, core js & useBuiltIns L09: source maps & debugging L10: babel vs swc/esbuild/tsc
Sibling guides: webpack vite debugging compilers, interpreters & JIT


Part 16. Tools.

Babel: Tools.
The staff engineer's instrument panel for the JavaScript compile layer, what each tool tells you, when to reach for it, and what to wire up before the build breaks.

Babel's "tools" are not one CLI with a hundred flags. They are a small constellation of inspectors, each of which answers a different question about a different phase of the parse becomes transform becomes generate pipeline. The amateur reaches for console.log in a plugin and squints at generated output. The staff engineer knows which instrument isolates which phase, so a "my transform isn't firing" question becomes a two minute answer instead of a two hour bisection. This page is that instrument panel. It assumes you already hold the vocabulary from the concepts ladder, AST, path, visitor, preset ordering, targets, source maps.

The toolbox at a glance.

The mental model: the top three tools inspect output, the middle tools inspect resolution and targets, and the bottom tools inspect the AST and the map. Match the tool to the phase you suspect, not to the phase that's convenient.

Core tools, deeply.

AST Explorer, the visitor's blueprint.

What it is. A live web tool that parses a snippet and shows you the tree. Select the Babel parser (not acorn or the default) so the node names match exactly what your visitor keys against.

How a staff engineer actually uses it. Not to "learn what an AST is", to write the visitor key before writing the visitor. You paste both the code you want to match and a near miss you want to skip, then diff the two subtrees to find the discriminating property. If you're transforming but must not touch foo.bar (member access without a call), AST Explorer shows you that the first is a CallExpression whose callee is a MemberExpression, and the second is a bare MemberExpression. That distinction is your visitor design. Writing the plugin without this step is how you ship a transform that mangles the wrong nodes.

One power move. Turn on the transform pane and paste your plugin source directly into AST Explorer. It runs your visitor against the tree live, so you edit the plugin and watch the output update keystroke by keystroke, a tighter loop than any local test watch setup, with the tree visible the whole time.

Blind spot. It shows you one snippet in isolation. It cannot tell you how your plugin behaves across a real file's scope, how it interacts with other plugins in the pipeline, or whether preset ordering will feed it already transformed input. It is a microscope, not a system view.

Babel REPL, the shareable minimal repro.

What it is. The official web REPL: left pane source, right pane output, with a config panel for presets, plugins, and target options.

How a staff engineer actually uses it. As the reduction target when triaging a bug. When someone says "preset env is emitting a helper we don't want," you don't debug it in their 2,000 file app. You reproduce it in the REPL with the smallest input that still misbehaves, then flip config options one at a time until the output changes. The REPL's value is that the config is a URL, you paste a link into the issue and the maintainer sees exactly what you see, no node modules state to reconcile.

One power move. Use it to prove ordering bugs. Put two plugins in the config, observe the output, swap their order, observe again. Because the REPL has no caching or filesystem state, the only variable is the order, which makes it the cleanest possible demonstration of the plugin before preset and first to last rules that bite everyone.

Blind spot. It runs a pinned Babel version with a curated plugin set, it is not your project. It won't reflect your installed version, your, your local plugins, or version skew between and a preset. Treat a REPL result as "this is how Babel behaves in principle," never as "this is what my build does."

and transformSync, ground truth.

What they are. runs your real, on disk config against real files. transformSync (and its async sibling transform) from runs Babel programmatically with an options object you control completely.

How a staff engineer actually uses them. The CLI is how you escape the "works in the REPL, breaks in the build" trap, it consumes your actual config resolution, so it's the arbiter when a browser tool and your build disagree. transformSync is the workhorse of plugin testing: you feed it an input string and an explicit plugins/presets array and assert on the returned code. This is the difference between a plugin you believe works and one you have evidence works. The concepts ladder's L08 handle uses exactly this pattern, fixture in, generated string out, asserted, because a plugin without fixture tests is a liability that silently rots as Babel versions move.

One power move. Script a two config diff. Call transformSync on the same source twice, once per config, and diff the two code strings. This is how you answer "what does bumping the target / flipping useBuiltIns / adding this plugin actually change in the output?" with a concrete artifact instead of a hunch. It's the mechanical core of the L05 and L06 handles.

Blind spot. Both tell you what Babel emits, neither tells you whether the emitted code runs correctly in the target engine. A transform can produce syntactically valid ES5 that's semantically wrong (a botched this capture, a broken helper). You still need to execute the output in the real target, or a matching test environment, to close that gap.

browserslist CLI, resolving the target mystery.

What it is. The standalone resolver  that turns a query string into the concrete list of browser/version pairs it selects.

How a staff engineer actually uses it. Whenever output is surprising, too many transforms, too few, a polyfill you didn't expect, the first question is "what does my query actually resolve to?" People think means "recent browsers"; it also drags in the last two versions of long dead browsers unless a clause excludes them. Running the query against the resolver turns an abstract argument about intent into a concrete list you can point at. It also surfaces the resolution precedence bug: a stray, a browserslist field in package.json, and a targets option in the Babel config can all be in play, and the CLI tells you which one won.

One power move. Run it with your config's environment  and inside CI to catch the "my laptop resolves a different browser set than the CI box" drift, the caniuse data table updates over time, so the same query can resolve differently as the underlying data ages. Pinning and periodically refreshing that data is a real maintenance concern, and this CLI is how you see it.

Blind spot. It resolves targets, not transforms. It tells you which browsers you're compiling for; it does not tell you which specific plugins will therefore include. For that you cross reference with the actual generated output or the preset's debug output.

The config resolution debugger, "which config even applied?".

What it is. Babel can log its own config resolution and the ordered list of plugins/presets it applied to a given file, surfaced through the CLI's verbose output and Babel's debug environment variable for config resolution. (Check current docs for the exact env var name and flag; the capability is stable even as the surface syntax shifts.)

How a staff engineer actually uses it. In a monorepo, the single hardest Babel question is not "what does my transform do" but "did my config even reach this file?" babel.config.json is project root and global; is package local; overrides and ignore/only further gate things. When a transform mysteriously doesn't fire for files under node modules or a sibling package, you turn on config debugging and read which config files Babel loaded and which plugins it stacked, in order, for that specific file. Nine times out of ten the answer is "the config you edited isn't the config that applies here", a resolution boundary problem, not a transform problem.

One power move. Diff the applied plugin list between a file that works and a file that doesn't. The delta is your bug, a missing overrides match, a boundary you forgot, or a preset that's present in one tree and absent in the other.

Blind spot. It tells you what applied, not why the output is wrong once it applied. Once you've confirmed the right plugins ran in the right order, you're back to AST level debugging.

Source map inspectors, keeping compiled code debuggable.

What they are. Your browser/Node devtools consuming the file, plus visualizers that render the raw mappings VLQ string as a position to position grid.

How a staff engineer actually uses them. Source maps are the tool you use and the artifact you debug. You use them constantly, breakpoints in original source only work because the map is correct. You debug them when breakpoints drift: a breakpoint that lands one function too low almost always means a plugin built replacement nodes without copying loc from the originals, zeroing out those mappings entries. The staff move is to think in terms of map composition, Babel emits a map, the bundler consumes and re emits, the minifier does it again, so "the breakpoint is wrong" becomes "which stage dropped or corrupted the map," which you bisect stage by stage.

One power move. When a map is suspect, inspect the raw mappings field with a visualizer rather than trusting the devtools overlay. The overlay hides gaps; the raw grid shows you exactly which generated columns have no origin, which points straight at the transform that forgot its location metadata.

Blind spot. A source map only maps positions. It cannot explain why a value is wrong at runtime, it'll faithfully map you to the right original line where the logic is broken, but the logic bug itself is yours to find. And a map that's internally consistent but points at the wrong sources root will send you confidently to a file that isn't the real origin.

Choosing under pressure.

The four situations you'll actually be in, and the tool to reach for first:
"My plugin isn't transforming the node I expected." Start in AST Explorer, not your plugin. Confirm the node's real type and shape, nine times out of ten your visitor key or your predicate is wrong, and the tree tells you instantly. Only after the shape checks out do you move to transformSync with a fixture.
" is emitting more/less than I expect." Start with the browserslist CLI to resolve your query to concrete browsers. Targets drive everything downstream; if the target set is wrong, chasing individual transforms is wasted motion. Then diff output with transformSync between the surprising config and a known good one.
"The transform works in the REPL but not in my build." Start with the config resolution debugger via the CLI. A REPL/build disagreement is almost never a transform bug, it's a config resolution or version skew bug. Find out which config files and plugins actually applied to the failing file before touching any visitor code.
"Breakpoints land on the wrong line / stack traces are off." Start in the source map inspector. Set sourceMaps and confirm whether the map itself is wrong (a Babel/plugin loc problem) or whether a later stage (bundler, minifier) broke the composition. Bisect the pipeline stage by stage; don't rewrite the plugin until you've proven Babel's own map is the culprit.

The through line: isolate the phase before you touch the code. Parse, resolve, transform, generate, map, each has its own instrument. Reaching for a plugin edit before you've localized the phase is the single most common way engineers waste an afternoon here.

Setup that pays rent.

The incident is not the time to add instrumentation. These are the things a staff engineer wires up before the build breaks, so that when it does the answer is already on screen.
Fixture tests for every custom plugin, from line one. Any plugin your project owns gets transformSync based input/output fixtures in the test suite (the L08 pattern). Babel and preset versions move underneath you; a plugin without fixtures is a silent regression waiting for a dependabot bump. This is the highest leverage rent payer on the list, it turns "did that version bump change our output?" from an investigation into a red test.
Source maps on in every environment that matters, including production error reporting. Decide deliberately where maps go. Turn them on in dev for debuggability, and emit them for production too but serve them privately to your error monitoring tool rather than the public CDN. If you wait until a production incident to wonder whether you have maps, your stack traces are already useless minified soup and the incident just got twice as long.
Pin and the corejs config version together, and pin. The concepts ladder is explicit that a corejs version mismatch causes silent polyfill injection gaps, the worst failure class, because nothing errors. Pin both, and schedule periodic refreshes so your target resolution doesn't silently drift as the data ages. Wiring this up front means "why is this polyfill missing in prod but not dev" never becomes a live question.
A one command config debug recipe in your README. Document the exact command that dumps applied config and plugin order for a given file. In a monorepo this is the first thing you'll want during an incident and the last thing you'll want to be googling under pressure. Make it a package.json script so anyone on the team can run it without re deriving the invocation.
A committed (or explicit targets), never an implicit default. An unstated target set means every engineer's build depends on a default that can shift with a dependency update. Make the target explicit and version controlled so "what are we compiling for" has a single, reviewable answer, and so a change to it shows up in a diff where someone can question it.
A build output artifact in CI you can diff across commits. Emit and store the generated output (or a hash/summary of it) so a PR that unexpectedly changes compiled output is visible in review. Compile layer regressions are invisible in source diffs by definition, the source looks fine, the output changed. Making the output diffable is how you catch a preset or target change before it ships.

See also.
Concepts ladder, the vocabulary and the rung by rung route up
Debugging at staff level, the playbook these tools feed into
Dictionary, every term, defined
Sibling guides: webpack vite typescript compilers, interpreters & JIT


Part 17. Dictionary.

Babel, JavaScript Compiler: Dictionary.
Exhaustive, alphabetically sorted glossary of Babel terms of art.
Entries are 1, 3 sentences; inline examples appear where they clarify meaning.
Version specific limits and pricing are intentionally omitted, verify current docs.

@babel/cli.

The official command line interface package for Babel. It exposes the babel (or ) command, letting you compile files or directories from a terminal without writing a Node script. Commonly used in package.json scripts during development or in CI pipelines.

@babel/core.

The heart of the Babel toolchain, the package that orchestrates parsing, traversal, and code generation. All programmatic Babel APIs (transformSync, transformAsync, transformFile, etc.) live here. Other tools (webpack loaders, Jest transformers, etc.) depend on and delegate work to it.

@babel/generator.

The package that serialates an AST back into JavaScript source text. It walks the AST and prints each node type according to its formatting rules, optionally emitting a source map. You rarely call it directly; calls it for you at the end of every transform pipeline.

@babel/parser.

Babel's JavaScript parser (formerly known as Babylon), forked from Acorn. It reads raw source text and produces an AST in a superset of the ESTree spec, with Babel specific extensions for Flow, TypeScript, JSX, decorators, and more. You can enable non standard syntax via parser plugins passed in the options object.

@babel/plugin transform runtime.

A plugin that rewrites code to import helpers and polyfills from instead of inlining them in every file. This reduces bundle size when many files would otherwise each contain copies of the same helper function. It also avoids patching global built ins, preventing global pollution.

@babel/preset env.

The canonical "smart" preset that automatically determines which transforms and polyfills a codebase needs based on a declared set of browser/Node targets. It consults compat data tables to decide which ES features are already supported natively and skips unnecessary transforms. Without explicit targets it defaults to transpiling everything to ES5, which is often more conservative than needed.

@babel/preset react.

The preset for transforming JSX syntax and React specific features. It bundles the JSX transform plugin and, depending on the runtime option, either the classic or automatic runtime. Commonly paired with in React project configurations.

@babel/preset typescript.

The preset that strips TypeScript type annotations so Babel can compile and files. It performs type erasure only, it does not type check; run separately for type safety. Because type checking is skipped, compilation is very fast.

@babel/runtime.

A runtime helper library installed as a production dependency when using. It contains shared helper functions (e.g., classCallCheck, extends) and, optionally, polyfill wrappers that the plugin rewrites your code to import. This avoids duplicating helpers inline across every compiled file.

@babel/traverse.

The package that walks an AST, visiting each node according to registered visitor functions. It manages the traversal order (depth first), tracks the current path and scope, and exposes mutation APIs so plugins can insert, remove, or replace nodes. Most of the actual transform logic in Babel plugins lives in visitors called by.

@babel/types.

A utility library that provides type checking predicates, builder functions, and assertion helpers for every AST node type Babel understands. Plugins use it to safely construct or validate nodes without manually assembling plain objects. It also ships structural equality helpers and node cloning utilities.

abstract syntax tree (AST).

A tree shaped data structure that represents the grammatical structure of source code without retaining every character of the original text (e.g., whitespace, comments are usually separate or discarded). Each node in the tree corresponds to a syntactic construct, a function declaration, an identifier, a binary expression, etc. Babel's entire pipeline, parse becomes traverse becomes generate, operates on this representation.

automatic runtime (JSX).

A JSX transform mode, introduced in React 17+, in which the compiler automatically imports the JSX factory (jsx, jsxs, Fragment) from without requiring at the top of every file. Enabled in by setting. Contrast with classic runtime.

babel loader.

A webpack loader that integrates Babel into the webpack compilation pipeline. When webpack encounters a or file, hands it off to, applies the configured plugins/presets, and returns the transformed source to webpack. Options can be passed inline in webpack.config.js or deferred to a babel.config.json /.

babel.config.json.

A project wide Babel configuration file placed at the repository root. Unlike, it applies to all files in the project, including those inside node modules if explicitly targeted, making it the right choice for monorepos and for tools like Jest that compile files outside the source tree. Supports, and variants for dynamic config.babelrc.

A file relative Babel configuration (also, ). Babel searches upward from the file being compiled and stops at the first package boundary (package.json), so it only applies to files within the same package. Preferred for library authors who want their config isolated from the consuming application.

binding.

In the context of Babel's scope analysis, a binding is the recorded association between an identifier name and the declaration that introduces it (variable, function parameter, import specifier, etc.). A Binding object tracks whether the identifier is a const, let, var, or function; how many times it is referenced; and all the NodePaths that reference it. Plugins use binding data to safely rename variables or detect unused declarations.

browserslist.

A widely adopted query syntax and configuration format ( or the browserslist key in package.json) for declaring which browsers and Node versions a project targets. reads browserslist queries (e.g., ) to decide which transforms to apply. Many other tools (Autoprefixer, ESLint, etc.) share the same browserslist config.

classic runtime (JSX).

The original JSX transform mode where every JSX expression is compiled to a call. This requires (or equivalent) to be present in every file using JSX, because the compiled output references React directly. Enabled in with, which is the historical default.

code generation.

See @babel/generator. The final stage in Babel's three stage pipeline (parse becomes traverse/transform becomes generate) where the mutated AST is printed back to JavaScript source text, optionally with a source map.

compat data.

The dataset (published as ) that records which JavaScript features are natively supported by which browser and Node versions. queries this table at build time to determine which transforms are redundant for the declared targets and can be skipped. Keeping up to date pulls in the latest compat data.

const enum.

A TypeScript construct that inlines enum member values at compile time, replacing all usages with their literal values and emitting no runtime object. Babel's type erasure approach cannot safely handle across files (it only sees one file at a time), so by default Babel treats like a regular enum. Use or compile with tsc if you need true inlining.

core js.

The most comprehensive JavaScript standard library polyfill collection, covering ES5 through the latest proposals. uses core js (v2 or v3, configurable) to inject polyfills for missing built ins (Promise, Array.from, Object.assign, etc.) when the useBuiltIns option is set. Always pin the major version in your config to avoid unexpected behavior changes.

decorators.

A Stage 3 (as of mid 2020s) JavaScript proposal for annotating classes, methods, and accessors with syntax. Babel supports decorators via (now ). There are two historically significant decorator specs, the legacy TypeScript/Babel spec and the newer TC39 spec, so the plugin's version option must match the spec your codebase targets.

downleveling.

The process of converting modern JavaScript syntax into older, more widely supported syntax. For example, transforming ES2022 class fields into ES5 constructor based property assignments is downleveling. Babel is primarily a downleveling tool; it does not add type checking or optimize performance.

enter / exit.

The two visit hooks available for each node type in a Babel visitor. enter is called when the traversal first reaches a node (before visiting its children); exit is called after all children have been visited. Most plugins use enter (which is the default when you provide just a function); exit is useful when a transformation depends on children already being processed.

entry mode.

A polyfill injection strategy for in which Babel replaces a single top level (or ) statement with individual imports for every polyfill the target environments are missing, regardless of whether your code uses those features. This gives complete coverage but may include unnecessary polyfills. See also usage mode.

esbuild.

An extremely fast JavaScript/TypeScript bundler and transpiler written in Go. Like Babel, it can strip TypeScript types and transform JSX, but it does not support the full Babel plugin ecosystem. Projects needing Babel specific transforms (custom plugins, certain proposals) cannot rely on esbuild alone; Vite uses esbuild for initial transforms and Rollup/Rolldown for bundling.

ESTree.

A community standard specification for the shape of JavaScript AST nodes, originally derived from Mozilla's SpiderMonkey parser API. Most JavaScript parsers (Acorn, Espree, Babel parser) produce ESTree compatible ASTs, though Babel extends ESTree with additional node types for JSX, Flow, TypeScript, and newer proposals. Interoperability between tools is easier when they share the ESTree baseline.

fixtures.

A testing pattern used in Babel's own plugin test suite where each test case is a directory containing an input.js file (source to transform) and an output.js file (expected result). The test runner compiles input.js with the plugin under test and asserts the output matches output.js. This pattern makes it easy to see exactly what a transform does and to update expected output by re running with an update flag.

global pollution.

The side effect of polyfills that modify built in prototypes or global objects (e.g., ) in a way that affects all code running in the same environment. This can cause conflicts if the polyfill and a third party library disagree on behavior. with corejs option mitigates global pollution by importing ponyfills (non mutating wrappers) instead.

helpers.

Small utility functions that Babel emits to support transformed syntax, for example, classCallCheck, inherits, or objectSpread. Without, Babel inlines a copy of each helper at the top of every file that needs it, bloating bundles. With the plugin, each file instead imports the helper from, sharing a single copy across the bundle.

isolatedModules.

A TypeScript compiler option ( in tsconfig.json) that restricts code to patterns that can be safely compiled one file at a time without cross file type information. Babel's TypeScript compilation is inherently single file, so enabling this option in tsconfig.json ensures you catch patterns that would break Babel (e.g., re exporting a type without the type keyword). It is the recommended pairing for Babel + TypeScript projects.

mappings.

The dense, base64 VLQ encoded string inside a source map's mappings field that records the correspondence between positions in generated output and positions in original source files. Each segment of the string encodes a generated column, source file index, original line, original column, and optionally a names index. Decoding mappings is how debuggers reconstruct which original line a generated line came from.

minification.

The process of reducing JavaScript file size by removing whitespace, shortening identifiers, eliminating dead code, and applying other size reducing transforms. Babel itself does not minify by default; dedicated tools like Terser or esbuild are used for that. Some Babel plugins (e.g., ) add minification transforms, but they are less battle tested than standalone minifiers.

node (AST node).

A single element in an Abstract Syntax Tree, represented as a plain JavaScript object with at least a type string field (e.g., ). Nodes contain child fields that may hold other nodes, arrays of nodes, or primitive values. The full set of node shapes Babel recognizes is documented in.

NodePath (path).

A wrapper object created by that pairs an AST node with its traversal context, its parent node, parent path, the key it lives under, and the current scope. Paths expose mutation methods (, ) and traversal helpers, making them the primary API surface plugins interact with rather than raw nodes.

plugin.

The fundamental extension unit in Babel. A plugin is a JavaScript function that returns an object with a visitor property (and optionally pre/post hooks and a name). Babel applies plugins in order; each plugin can inspect and mutate the AST during traversal. Plugins are more granular than presets, a preset is typically a curated collection of plugins.

polyfill.

Code that implements a JavaScript built in (e.g., Promise, Symbol, Array.prototype.flat) in environments where it is not natively available. Unlike syntax transforms, polyfills run at runtime and patch the environment. Babel itself handles syntax; polyfilling built ins requires a separate library like core js and is wired in via 's useBuiltIns option.

preset.

A shareable, named collection of Babel plugins (and sometimes parser plugins and configuration defaults) bundled as a single npm package. Presets let projects opt into a curated transformation set with one config entry rather than listing every plugin individually. Examples. Presets are applied in reverse order in the config array.

React.createElement.

The runtime function that Classic JSX compiles down to. becomes. This is why classic runtime JSX required React to be in scope. The automatic runtime replaces this with the jsx/jsxs imports and removes the need to reference React directly.

scope.

In Babel's traversal model, a Scope object attached to each NodePath that models lexical scoping for the current position in the AST. It tracks all Bindings visible from that scope, provides helpers for generating unique identifier names, and lets plugins query or rename variables without accidentally colliding with other identifiers. Scope objects form a linked list chain mirroring the nesting of lexical scopes in the source.

source map.

A JSON file (or inline data URL) that maps positions in generated/minified output back to positions in the original source. Browsers and debuggers use source maps to show original code in stack traces and breakpoints. Babel generates standard v3 source maps; the format is defined by the Source Map Specification maintained by the TC39 source map working group.

sourceMappingURL.

A comment appended to the bottom of a generated file that tells the browser or debugger where to find the source map. It looks like for an external file, or for an inline source map. Build tools write this comment automatically when source map generation is enabled.

sourcesContent.

An optional field in a source map JSON object that embeds the full text of each original source file directly inside the map. When present, debuggers can display original source code without fetching the originals from a server. Babel can be configured to include or exclude sourcesContent depending on the use case.

source to source compiler.

A compiler whose input and output are both source code in a high level language, as opposed to native machine code or bytecode. Babel is a source to source compiler: it reads JavaScript (or TypeScript/JSX) text and outputs JavaScript text. Also called a transpiler.

swc.

A Rust based JavaScript/TypeScript compiler designed as a fast drop in replacement for Babel. It supports most common Babel transforms and is significantly faster due to native execution. The trade off is that swc does not support the full Babel plugin API (plugins must be written in Rust or via a limited JavaScript plugin interface), so projects with custom Babel plugins may not be able to migrate directly.

syntax plugin.

A Babel plugin that only enables a parser feature so that Babel can parse unfamiliar syntax without throwing an error, but does not actually transform that syntax. For example, lets Babel parse decorator syntax so that other plugins can then act on those nodes. Transform plugins usually automatically enable their corresponding syntax plugin.

targets.

The set of browser versions, Node versions, or other environments a project is compiled for, declared in config or in a browserslist config. Babel uses targets to determine which modern syntax is already supported natively (and thus doesn't need transformation) and which requires downleveling. Example.

tokenization.

The first sub step inside parsing, where raw source text is broken into a flat sequence of tokens, keywords, identifiers, operators, string literals, punctuation, etc., before the parser builds the AST from those tokens. Babel's parser handles tokenization internally; you rarely interact with tokens directly unless writing a custom parser plugin.

transform plugin.

A Babel plugin that both enables a syntax parser feature and provides visitor logic to rewrite that syntax into something else. For example, enables arrow function syntax parsing and rewrites each arrow function into a regular function expression. Most of the transforms in are composed of individual transform plugins.

transformSync.

A synchronous API on that accepts source code (as a string) plus options, runs the full parse becomes traverse becomes generate pipeline, and returns an object containing. Used in Node scripts, custom build tooling, and test utilities. transformAsync is the Promise based equivalent; transformFile / transformFileAsync accept file paths.

transpiler.

Informal synonym for source to source compiler. In the JavaScript ecosystem "transpiler" is used specifically for tools that convert between language dialects or syntax versions, e.g., ES2022 to ES5, TypeScript to JavaScript, JSX to plain JS. Babel is the canonical JavaScript transpiler, though swc and esbuild cover overlapping territory.

tree shaking.

A dead code elimination technique performed by bundlers (Rollup, webpack, esbuild) that removes exported module members that are never imported anywhere in the dependency graph. Babel itself does not tree shake; it operates file by file. However, Babel's output must preserve ES module import/export syntax (rather than converting to CommonJS) for bundlers to perform tree shaking. Setting 's modules option to false preserves ESM syntax.

tsc.

The TypeScript compiler CLI. Unlike Babel, tsc performs full type checking in addition to emitting JavaScript. In projects that use Babel for compilation speed, is run separately (often in CI) purely for type checking. See also isolatedModules.

tuple options form.

A pattern in Babel config arrays where a plugin or preset is specified as a two element array instead of a bare string. For example. The options object is passed to the plugin/preset factory function. A three element form is also valid and lets you apply the same plugin twice with different options by giving each instance a unique name.

type erasure.

The approach takes to handling TypeScript: it simply removes all type annotations, interface declarations, type aliases, and other type only constructs from the source, leaving behind valid JavaScript. No type checking is performed. This is fast but means type errors will not cause compilation to fail, a separate tsc invocation is required for that.

usage mode.

A polyfill injection strategy for in which Babel statically analyzes each file and injects only the specific core js imports needed for the built ins actually used in that file, limited to what the target environments are missing. This produces smaller bundles than entry mode because unused polyfills are never included. It is a best effort static analysis, not a guarantee of completeness.

visitor pattern.

A design pattern where logic is separated from the data structure it operates on by providing a "visitor" object whose methods are dispatched based on the type of each node visited. In Babel, a visitor is a plain object mapping AST node type names to handler functions. calls the appropriate handler as it walks the AST.

VLQ encoding (Variable Length Quantity).

A base64 encoded, variable width integer format used in the mappings field of source maps. Each segment is a sequence of base64 characters encoding signed integers of arbitrary magnitude, using continuation bits to span multiple characters. Babel's source map emitter encodes positions in VLQ; consumers (browsers, tools) decode VLQ to reconstruct the original to generated position mapping.

This dictionary reflects the Babel ecosystem as understood through training data up to mid 2025. Always cross reference with the official Babel documentation at babeljs.io for the current state of any API, plugin, or option.
