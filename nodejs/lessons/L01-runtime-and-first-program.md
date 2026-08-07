# What Node Is and Running Your First Program

> **JavaScript escaped the browser**: Node is a runtime that runs V8-compiled JavaScript on your machine, with a filesystem, a process, and a network stack — but no DOM, no `window`, and no user clicks.

**Tier:** Beginner  ·  **Lesson handle:** Write a single-file CLI script that reads arguments and an env var, prints to stdout, errors to stderr, and exits with a meaningful exit code — run it both via the REPL and as a file.

---

## Intuition

JavaScript was born inside a very specific cage: the browser. Everything there is arranged around "a user loaded a webpage" — a `window` because there is literally a window, a `document` because there is a page, events because a person clicked something.

Node opens the cage door and lets the language walk out into the operating system. The browser-specific walls (`window`, `document`, `localStorage`) are gone. In their place you get what every serious server-side runtime — Python, Ruby, Go — provides: the filesystem, the network stack, the process environment, standard streams, and exit codes. (Modern Node even ships a global `fetch`, so that one browser API followed JavaScript out of the cage.)

Think of V8 (Google's JavaScript engine, the same one Chrome uses) as a very powerful calculator that executes JavaScript at near-native speed. Node is the desk that calculator sits on: paper to write results on (`stdout`), a slot for input (`stdin`), a filing cabinet (`fs`), a telephone (`net`/`http`), and a clock (`timers`). The calculator computes; the desk provides the tools.

That desk is built on two pillars:

1. **V8** — the JavaScript engine. It compiles your JS to machine code, manages memory, and runs the garbage collector.
2. **libuv** — a C library that handles I/O asynchronously across every OS. When you read a file or open a socket, libuv farms the work out to the operating system and comes back to V8 with the result when it is ready. This is why Node can hold thousands of open connections without a thread per connection.

Around those pillars sits a thin layer of C++ bindings that wire Node's built-in modules (`fs`, `http`, `crypto`, etc.) into V8. You almost never touch the bindings directly, but they explain why `require('fs')` is not magic — it is a named bridge to C++ code backed by libuv.

```mermaid
graph TD
    JS["Your JavaScript (app.js)"] --> API["Node built-in modules<br/>fs · http · crypto · timers"]
    API --> BIND["C++ bindings"]
    BIND --> V8["V8 engine<br/>compiles + runs JS, GC"]
    BIND --> UV["libuv<br/>event loop, async I/O, thread pool"]
    UV --> OS["Operating system<br/>files · sockets · processes"]
```

**Your code talks to Node's built-in modules, which bridge into V8 (execution) and libuv (async I/O against the OS).**

> **Common misconception:** Node is not a language and not a framework. The language is JavaScript; Node is a *runtime* — the program that hosts and executes your JavaScript outside a browser.

---

## What's actually happening

### The process model

When you type `node app.js`, the operating system creates a new **process** — an isolated address space with its own memory, file descriptor table, and environment variables. Inside it, V8 starts, reads your file, compiles it (optimizing hot paths to machine code), and begins executing.

Your code runs on a **single thread** — the main V8 thread. This is the central fact of Node programming: there is no implicit parallelism. If your code runs `for (let i = 0; i < 1e9; i++) {}`, nothing else can run until the loop finishes. For I/O-bound work (files, network, databases) this does not matter, because libuv hands the I/O to the OS and your thread stays free. The event loop gets full treatment in L04.

> **Common misconception:** "Single-threaded" does not mean Node can only do one thing at a time. Your *JavaScript* runs on one thread, but libuv and the OS carry out many I/O operations concurrently underneath it.

### Globals you get (and don't get)

In a browser the global object is `window`. In Node you have `globalThis` (the language-level universal global, which also works in browsers) and `global` (a Node-specific alias). Neither has `document`, `location`, or `navigator`.

What you do get on every Node global scope:

| Name | What it is |
|---|---|
| `process` | The running process — argv, env, streams, exit |
| `__dirname` | Absolute path to the directory of the current file (CommonJS only) |
| `__filename` | Absolute path to the current file (CommonJS only) |
| `Buffer` | Binary data class (a `Uint8Array` subclass) for working with raw bytes |
| `setTimeout` / `setInterval` | Timer functions (same names, slightly different behavior) |
| `console` | Writes to stdout/stderr — same API as browsers |
| `require` | Load a module (CommonJS only — ESM uses `import`) |

Modules are covered in L02; for now treat `require` as a black box that loads built-in and third-party code.

### `process` in detail

`process` is the most important object for a beginner to internalize. It is an instance of `EventEmitter` (more in L05) and exposes:

**`process.argv`** — an array of strings: the command line that launched Node. Element `[0]` is the path to the `node` executable, `[1]` is the path to the script, and everything after that is what you typed.

```
$ node app.js hello world --name=Alice
process.argv === [
  '/usr/local/bin/node',   // argv[0]
  '/home/user/app.js',     // argv[1]
  'hello',                 // argv[2]
  'world',                 // argv[3]
  '--name=Alice'           // argv[4]
]
```

**`process.env`** — a plain object of the environment variables inherited from the shell. `process.env.PORT` gives you the `PORT` variable as a string, or `undefined` if unset. Environment variables are always strings — if you need a number, parse it yourself.

**`process.exit(code)`** — terminates the process immediately with the given integer exit code. `0` means success (the same convention every Unix program uses); any non-zero value signals failure, and the specific code can carry meaning for shell scripts. `process.exit()` with no argument defaults to `0`.

**`process.stdout`** / **`process.stderr`** / **`process.stdin`** — the three standard streams. `process.stdout.write('hello')` writes bytes directly; `console.log()` calls `process.stdout.write` under the hood and appends a newline. `process.stderr` is a separate stream — important because CI pipelines, log aggregators, and shell redirects treat stdout and stderr independently. Errors go to stderr; normal output goes to stdout.

```mermaid
flowchart TD
    A[Your script produces a line of output] --> B{Is it the program's intended output?}
    B -- Yes --> C["stdout — console.log()"]
    C --> E[Exit 0 when done]
    B -- "No — error, warning, diagnostics" --> D["stderr — console.error()"]
    D --> F["process.exit(nonZero)<br/>or process.exitCode = n"]
```

**Decision rule: intended output → stdout + exit 0; errors → stderr + non-zero exit.**

### The REPL

Running `node` with no arguments drops you into the **Read-Eval-Print Loop**: it reads a line, evaluates it as JavaScript, prints the result, and loops. It is the fastest way to test an expression or a Node API without creating a file. Worth knowing:

- `_` holds the last evaluated value.
- `.help` lists REPL commands.
- `.exit` or `Ctrl+D` exits.
- Tab completion works on Node globals and `require`d modules.

The REPL does not persist state between sessions — a scratch pad, not a place to write production code.

### Version management

Node releases major versions on a predictable schedule. Even-numbered majors become **LTS** (Long-Term Support) releases and receive security patches for several years; odd-numbered majors are Current releases that age out faster.

A single global Node install is fine for experiments, but on a real project you pin the version so every developer and CI runner uses exactly the same one. The standard tool is a **version manager** — most commonly `nvm` (Unix/Mac) or `fnm` (cross-platform, faster). Both install multiple Node versions and switch per directory, recording the version in a `.nvmrc` or `.node-version` file you commit. Check the tools' current documentation for installation steps, since those change between releases.

As a companion, the `"engines"` field in `package.json` declares the minimum Node version your package requires; npm and other package managers can warn when the installed Node does not satisfy it.

### `package.json` basics

Every non-trivial Node project has a `package.json` in its root — at minimum a JSON object with a `name` and a `version`. It is the manifest that npm (and Yarn, pnpm, Bun, etc.) read to understand your project. Key fields for a beginner:

```json
{
  "name": "my-cli",
  "version": "1.0.0",
  "description": "A tiny CLI example",
  "main": "app.js",
  "scripts": {
    "start": "node app.js"
  },
  "engines": {
    "node": ">=20"
  }
}
```

`scripts` is a dictionary of shell commands you run with `npm run <key>` (`npm start` is shorthand for `npm run start`). Scripts run in a shell with `./node_modules/.bin` on the PATH, which is how tools like `eslint` work without a global install.

`npm init` creates a `package.json` interactively; `npm init -y` creates one instantly with defaults — usually what you want when following a lesson.

---

## The workflow (copy this)

Follow these steps exactly. Each has a concrete check.

**1. Install a version manager and pin Node.**

Install `nvm` (Mac/Linux) or `fnm` (Windows/cross-platform) per their current documentation. Then install and pin an LTS version:

```bash
# with nvm
nvm install --lts
nvm use --lts
echo "$(node --version)" > .nvmrc

# with fnm
fnm install --lts
fnm use lts-latest
node --version > .node-version
```

Check: `node --version` and `npm --version` each print a version number.

**2. Create a project directory.**

```bash
mkdir node-hello && cd node-hello
npm init -y
```

Check: `ls` (or `dir` on Windows) shows a `package.json`.

**3. Open the REPL and poke around.**

```bash
node
```

At the `>` prompt, type:

```js
> 1 + 1
> process.platform
> process.version
> process.env.HOME   // or process.env.USERPROFILE on Windows
> .exit
```

Check: You see output for each line. `.exit` returns you to the shell.

**4. Create `app.js`.**

Copy the scaffold from the next section and open it in your editor.

**5. Run the script with arguments.**

```bash
node app.js Alice 42
```

Check: You see the expected output on stdout.

**6. Run it with a missing argument to trigger the error path.**

```bash
node app.js
```

Check: You see an error message on stderr and the shell reports exit code `1`.

```bash
echo $?    # Unix
# or
echo $LASTEXITCODE   # PowerShell
```

**7. Pass an environment variable.**

```bash
GREETING="Hola" node app.js Alice 42    # Unix
# or in PowerShell
$env:GREETING="Hola"; node app.js Alice 42
```

Check: The greeting changes.

---

## Produce the artifact

Create `app.js` with the following content. Read every comment — they are load-bearing.

```js
// app.js
// A minimal CLI that demonstrates the irreducible Node basics:
//   - process.argv   (command-line arguments)
//   - process.env    (environment variables)
//   - process.stdout / process.stderr  (output streams)
//   - process.exit   (exit codes)
//   - console.log / console.error  (the friendly wrappers)

// argv[0] = node executable path
// argv[1] = path to this script
// argv[2] = first user-provided argument
// argv[3] = second user-provided argument
const [, , name, ageString] = process.argv;

// Validate: both arguments are required.
// When validation fails we write to stderr (not stdout) and exit non-zero.
if (!name || !ageString) {
  // console.error writes to process.stderr under the hood.
  console.error('Usage: node app.js <name> <age>');
  console.error('Example: node app.js Alice 30');
  // Exit code 1 means "general error" by convention.
  process.exit(1);
}

// Environment variables are always strings (or undefined).
// Provide a default so the script works without the variable set.
const greeting = process.env.GREETING ?? 'Hello';

// Parse the age. If it is not a valid number, tell the user clearly.
const age = Number(ageString);
if (Number.isNaN(age) || age < 0) {
  console.error(`Error: "${ageString}" is not a valid age.`);
  process.exit(2); // exit code 2 = misuse of command / bad argument
}

// Normal output goes to stdout via console.log.
console.log(`${greeting}, ${name}!`);
console.log(`You are ${age} years old.`);
console.log(`Node version: ${process.version}`);
console.log(`Platform:     ${process.platform}`);
console.log(`Script path:  ${process.argv[1]}`);

// A zero exit (implicit when the script finishes normally) means success.
// You can be explicit:
// process.exit(0);
// But it is usually unnecessary — Node exits 0 when the event loop drains.
```

Run it several ways and observe:

```bash
# Happy path
node app.js Alice 30
# Expected: Hello, Alice! / You are 30 years old. / etc.

# Missing arguments — check stderr and exit code
node app.js
echo $?   # should print 1

# Bad age argument
node app.js Alice notanumber
echo $?   # should print 2

# Custom greeting via environment variable
GREETING="Howdy" node app.js Bob 25
# Expected: Howdy, Bob!

# Redirect stderr separately from stdout
node app.js Alice 30 2>/dev/null    # stderr suppressed
node app.js 2>err.txt               # stderr captured to file
```

---

## Pitfalls

**Pitfall 1: Forgetting that `process.argv[0]` and `[1]` are not your arguments.**

New Node developers write `process.argv[0]` expecting the first argument they typed — it is the path to the `node` binary. Your first real argument is always at index `[2]`. The idiomatic fix is the destructuring pattern `const [, , first, second] = process.argv`: the two leading commas skip the noise.

**Pitfall 2: Treating environment variables as anything other than strings.**

`process.env.PORT` gives you `"3000"`, not `3000`. Passing it to a function that expects a number silently produces `NaN` or a type error. Always coerce: `const port = Number(process.env.PORT) || 3000`. A missing variable is `undefined`, not an empty string — defensive code checks for both: `if (!process.env.SECRET)`.

**Pitfall 3: Writing errors to `stdout` instead of `stderr`.**

`console.log` goes to stdout. Anything that is not intended output — validation errors, stack traces, warnings — belongs on stderr via `console.error`. This matters the moment someone pipes your script's output into another program or log aggregator: errors mixed into stdout corrupt the data stream.

**Pitfall 4: Forgetting to call `process.exit` after writing an error.**

Writing to stderr is not enough. Without a non-zero exit, Node exits `0` when the event loop drains, telling the shell "everything was fine" — and calling shell scripts silently continue instead of failing. Always pair an error message with `process.exit(nonZero)`.

**Pitfall 5: Calling `process.exit` when you have pending async work.**

`process.exit` is immediate and brutal: it kills the process before pending promises resolve, before open file handles flush, before cleanup callbacks run. If you are doing async work (L03), exit only after that work is done — or set `process.exitCode = 1`, which records the exit code to use when the event loop drains naturally, without forcing a stop.

**Pitfall 6: Confusing `__dirname` with the current working directory.**

`__dirname` is the directory containing the source file currently executing. `process.cwd()` is where you ran `node` from. They often match during development, then diverge the moment someone runs your tool from a different directory. Path relative to your source file → `__dirname`. Path relative to where the user is standing → `process.cwd()`. Confusing them is a classic source of "file not found" bugs in deployed code.

**Pitfall 7: `__dirname` does not exist in ESM.**

If a file has the `.mjs` extension or `package.json` sets `"type": "module"`, you are in ESM mode, and CommonJS globals like `__dirname` and `__filename` do not exist. The replacement:

```js
import { fileURLToPath } from 'url';
import { dirname } from 'path';
const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);
```

Verbose but correct. L02 covers the full CommonJS vs ESM story.

**Pitfall 8: Installing Node globally without a version manager.**

A system-wide Node install means every project shares the same version — when one project needs Node 18 and another needs Node 22, you are stuck. Install a version manager first, always.

---

## Terms used

**Runtime** — software that executes programs written in a language. Node is the runtime that executes JavaScript outside the browser, providing the environment (memory management, I/O, timers) code runs inside.

**V8** — Google's open-source JavaScript and WebAssembly engine, written in C++. Compiles JavaScript to machine code and manages the garbage-collected heap. Both Chrome and Node use V8.

**libuv** — a cross-platform C library providing Node's event loop, thread pool, and asynchronous I/O. When Node opens a file or a network connection, libuv handles the OS-level work so V8 does not block.

**Process** — a running instance of a program, isolated by the OS with its own memory space, file descriptors, and environment. Each `node` invocation is one process.

**`process`** — the Node global object representing the current process. Contains `argv`, `env`, `stdin`, `stdout`, `stderr`, and `exit`.

**`process.argv`** — array of command-line arguments. `[0]` is the node binary path, `[1]` is the script path, `[2]` onward are user-supplied values.

**`process.env`** — object containing environment variables as string key-value pairs.

**`process.exit(code)`** — immediately terminates the Node process with the given integer exit code.

**Exit code** — an integer a process returns to the OS when it finishes. `0` means success; non-zero means failure. Shells and CI systems check it to decide whether to continue.

**Standard streams** — the three default I/O channels every process has: `stdin` (input), `stdout` (normal output), `stderr` (error output). Each can be piped, redirected, and filtered independently.

**REPL** — Read-Eval-Print Loop. An interactive prompt that evaluates JavaScript one expression at a time. Launched by running `node` with no arguments.

**`__dirname`** — CommonJS-only global. The absolute filesystem path to the directory containing the currently executing file.

**`__filename`** — CommonJS-only global. The absolute filesystem path of the currently executing file.

**`globalThis`** — the universal global object. In a browser it is `window`; in Node it is `global`. `globalThis` is the spec-defined name that works in both.

**`package.json`** — the manifest file for a Node project. Records name, version, dependencies, scripts, and engine requirements. Read by npm and other package managers.

**Version manager** — a tool (nvm, fnm, volta) that installs and switches between multiple Node versions on one machine. Enables per-project version pinning.

**LTS (Long-Term Support)** — Node releases designated for extended maintenance. Even-numbered majors (18, 20, 22, …) become LTS. Prefer LTS for production work.

**CommonJS (CJS)** — the original Node module system. Uses `require()` to load modules and `module.exports` to expose them. Files are `.js` by default unless `package.json` says `"type": "module"`.

**ESM (ECMAScript Modules)** — the standard JavaScript module system from the language specification. Uses `import` and `export`. Files end in `.mjs` or live in a package with `"type": "module"`.

---

## Going deeper

You now have the outermost shell of Node: what it is, how to install it safely, how to run code, and how to talk to the OS through `process`. Every subsequent lesson assumes you can run a script, read arguments, check environment variables, and interpret exit codes.

The next piece is the module system. Node has two — CommonJS and ESM — and they coexist in sometimes confusing ways. How `require` resolves a path, what `module.exports` really is, and how ESM's `import` differs affects every line you write and every dependency you install.

**L02 — Modules: CommonJS and ESM** picks up exactly here: the resolution algorithm, authoring code that works in both systems, and the interop traps (a CJS file `require`-ing an ESM module, and vice versa) that confuse engineers at every level.

---

## Check yourself

1. What are Node's two core pillars, and which one is responsible for async I/O?
2. In `node app.js Alice 42`, what is at `process.argv[0]`, `[1]`, `[2]`, and `[3]`?
3. Your script prints an error message but the calling shell script keeps going as if nothing failed. What two things did the script probably get wrong?
4. When should you use `process.exitCode = 1` instead of `process.exit(1)`?
5. What is the difference between `__dirname` and `process.cwd()`, and when does the difference bite?

<details><summary>Answers</summary>

1. **V8** (compiles and executes JavaScript, manages memory/GC) and **libuv** (event loop, thread pool, asynchronous I/O). libuv handles async I/O by delegating to the OS.
2. `[0]` = path to the `node` executable, `[1]` = path to `app.js`, `[2]` = `'Alice'`, `[3]` = `'42'` (a string, not a number).
3. It probably wrote the error to **stdout** instead of stderr (`console.log` instead of `console.error`), and/or it never exited with a **non-zero exit code**, so Node exited `0` and the shell saw success.
4. When there may be pending async work. `process.exit(1)` kills the process immediately — unresolved promises and unflushed handles are dropped. `process.exitCode = 1` records the code and lets the event loop drain naturally.
5. `__dirname` is the directory of the source file being executed; `process.cwd()` is the directory the user ran `node` from. They diverge when your tool is run from a different directory than it lives in — causing "file not found" bugs if you used the wrong one.

</details>

---

## TL;DR

- Node = **runtime**, not a language or framework: V8 executes your JavaScript, libuv does async I/O against the OS.
- Your JS runs on **one thread**; libuv/OS handle concurrent I/O underneath. CPU-bound loops block everything.
- No `window`/`document`; instead you get `process`, `Buffer`, `__dirname`/`__filename` (CJS only), and `require`.
- `process.argv`: `[0]` node binary, `[1]` script path, your arguments start at `[2]`.
- `process.env` values are **always strings** (or `undefined`) — coerce numbers yourself.
- Intended output → **stdout** (`console.log`); errors/diagnostics → **stderr** (`console.error`).
- Exit `0` = success; pair every error message with a **non-zero exit** (`process.exit(n)` or `process.exitCode = n`).
- `process.exit` is immediate and drops pending async work; prefer `process.exitCode` when anything may still be in flight.
- Pin Node per project with a version manager (nvm/fnm) + `.nvmrc`/`.node-version`; prefer even-numbered **LTS** majors.
- `package.json` is the project manifest: `scripts` run via `npm run`, `engines` declares the required Node version.
