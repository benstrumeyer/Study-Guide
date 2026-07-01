# What Node Is and Running Your First Program

> **JavaScript escaped the browser**: Node is a runtime that runs V8-compiled JavaScript on your machine, with a filesystem, a process, and a network stack — but no DOM, no `window`, and no user clicks.

**Tier:** Beginner  ·  **Lesson handle:** Write a single-file CLI script that reads arguments and an env var, prints to stdout, errors to stderr, and exits with a meaningful exit code — run it both via the REPL and as a file.

---

## Intuition

Picture JavaScript as a language that was born inside a very specific cage: the browser. Inside that cage everything is arranged around the idea of "a user loaded a webpage." There is a `window` object because there is literally a window. There is a `document` because there is a page. Events fire because a person clicked something.

Node opens the cage door and lets the language walk out into the operating system.

Once it is out, JavaScript is just a language — fast, event-driven, garbage-collected. The browser-specific cage walls (`window`, `document`, `localStorage`, `fetch` as it was originally implemented) are gone. In their place you get a different set of walls that match where you actually are: the filesystem, the network stack, the process environment, standard streams, and exit codes. These are the walls of every serious server-side runtime, the same ones you would find in Python, Ruby, or Go.

The analogy that makes this concrete: think of V8 (Google's JavaScript engine, the same one Chrome uses) as a very powerful calculator that understands JavaScript syntax and can execute it at near-native speed. Node is the desk that calculator sits on — it provides the calculator with paper to write results on (`stdout`), a slot to accept input (`stdin`), a filing cabinet (`fs`), a telephone (`net`/`http`), and a clock (`timers`). The calculator does the computation; the desk provides the tools.

That desk is built on two pillars:

1. **V8** — the JavaScript engine. It compiles your JS to machine code, manages memory, and runs the garbage collector.
2. **libuv** — a C library that handles I/O asynchronously across every OS. When you read a file or open a socket, libuv farms that out to the operating system and comes back to V8 with the result when it is ready. This is why Node can handle thousands of open connections without spawning a thread per connection.

Surrounding those two pillars is a thin layer of C++ bindings that wire Node's built-in modules (`fs`, `http`, `crypto`, etc.) into V8 so that your JavaScript code can call them. You almost never touch those bindings directly, but knowing they exist explains why `require('fs')` is not magic — it is a named bridge to C++ code that libuv ships.

---

## What's actually happening

### The process model

When you type `node app.js` in your terminal, the operating system creates a new **process** — an isolated address space with its own memory, file descriptor table, and environment variables. Node owns that process. Inside it, V8 starts up, reads your file, compiles it to bytecode (and then optimizes hot paths to machine code), and begins executing.

Your code runs on a **single thread** — the main V8 thread. This is the central fact of Node programming. There is no implicit parallelism. If your code does `for (let i = 0; i < 1e9; i++) {}`, nothing else can run while that loop runs. This sounds like a limitation and it is — but for I/O-bound work (reading files, making network requests, querying databases), it does not matter because libuv hands I/O off to the OS and your thread stays free. We will explore the event loop in depth in L04.

### Globals you get (and don't get)

In a browser you have `window` as the global object. In Node you have `globalThis` (which also works in browsers — it is the language-level universal global) and `global` (Node-specific alias). Neither has `document` or `location` or `navigator`.

What you do get on every Node global scope:

| Name | What it is |
|---|---|
| `process` | The running process — argv, env, streams, exit |
| `__dirname` | Absolute path to the directory of the current file (CommonJS only) |
| `__filename` | Absolute path to the current file (CommonJS only) |
| `Buffer` | Binary data class — Node's answer to the browser's `ArrayBuffer` |
| `setTimeout` / `setInterval` | Timer functions (same names, slightly different behavior) |
| `console` | Writes to stdout/stderr — same API as browsers |
| `require` | Load a module (CommonJS only — ESM uses `import`) |

We will cover modules in L02, so for now treat `require` as a black box that loads built-in and third-party code.

### `process` in detail

`process` is the most important object in Node for a beginner to internalize. It is an instance of `EventEmitter` (more on that in L05) and it exposes:

**`process.argv`** — an array of strings representing the command-line arguments used to launch Node. The first element is always the path to the `node` executable. The second is always the path to the script being run. Everything after that is whatever you typed on the command line.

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

**`process.env`** — a plain object whose keys and values are the environment variables inherited from the shell that launched Node. Accessing `process.env.PORT` gives you the `PORT` environment variable as a string (or `undefined` if it was not set). Environment variables are always strings — if you need a number, parse it yourself.

**`process.exit(code)`** — terminates the Node process immediately with the given integer exit code. Exit code `0` means success by convention (the same convention used by every Unix program). Any non-zero value signals failure. The exact non-zero code can carry meaning your shell scripts read. If you call `process.exit()` without an argument it defaults to `0`.

**`process.stdout`** / **`process.stderr`** / **`process.stdin`** — the three standard streams. `process.stdout.write('hello')` writes bytes directly. `console.log()` calls `process.stdout.write` under the hood and appends a newline. `process.stderr` is a separate stream — important because many tools (CI pipelines, log aggregators, shell redirects) separate stdout from stderr. Errors go to stderr; normal output goes to stdout.

### The REPL

Running `node` with no arguments drops you into the **Read-Eval-Print Loop**. The REPL reads a line, evaluates it as JavaScript, prints the result, and loops. It is the fastest way to verify a JavaScript expression or experiment with a Node API without creating a file. The REPL has a few tricks worth knowing:

- `_` holds the last evaluated value.
- `.help` lists REPL commands.
- `.exit` or `Ctrl+D` exits.
- Tab completion works on Node globals and `require`d modules.

The REPL is a sandbox — it does not persist state between sessions. Treat it like a scratch pad, not a place to write production code.

### Version management

Node releases new major versions on a predictable schedule. Even-numbered majors become **LTS** (Long-Term Support) releases and receive security patches for several years. Odd-numbered majors are Current releases that receive features but age out faster.

Running a single globally-installed Node is fine for personal experiments, but on a real project you need to pin the version so every developer and every CI runner uses exactly the same one. The standard tool for this is a **version manager** — the two most popular are `nvm` (Unix/Mac) and `fnm` (cross-platform, faster). Both let you install multiple Node versions and switch between them per directory. The version gets recorded in a `.nvmrc` or `.node-version` file that you commit to your repo. Check those tools' current documentation for exact installation steps, since installation procedures change between releases.

A companion file, `package.json` with an `"engines"` field, lets you declare the minimum Node version your package requires. `npm` and other package managers read this and can warn if the installed Node does not satisfy the constraint.

### `package.json` basics

Every non-trivial Node project has a `package.json` in its root. At minimum this file is a JSON object with a `name` and a `version`. It is the manifest that npm (and Yarn, pnpm, Bun, etc.) read to understand your project. The key fields for a beginner:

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

`scripts` is a dictionary of shell commands you can run with `npm run <key>`. `npm start` is a shorthand for `npm run start`. Scripts run in a shell that has `./node_modules/.bin` on the PATH, which is how tools like `eslint` can be invoked without a global install.

`npm init` creates a `package.json` interactively. `npm init -y` creates one instantly with defaults, which is what you usually want when following along with a lesson.

---

## The workflow (copy this)

Follow these steps exactly. Each one has a concrete check so you know it worked.

**1. Install a version manager and pin Node.**

Install `nvm` (Mac/Linux) or `fnm` (Windows/cross-platform) according to their current documentation. Then install and pin an LTS version:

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

Check: `node --version` prints a version number. `npm --version` also prints a version number.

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

New Node developers often write `process.argv[0]` expecting the first argument they typed. It is the path to the `node` binary. Your first real argument is always at index `[2]`. The destructuring pattern `const [, , first, second] = process.argv` is the idiomatic fix — the two leading commas skip the noise.

**Pitfall 2: Treating environment variables as anything other than strings.**

`process.env.PORT` gives you `"3000"`, not `3000`. Passing it directly to a function that expects a number silently produces `NaN` or a type error. Always coerce: `const port = Number(process.env.PORT) || 3000`. Similarly, a missing variable is `undefined`, not an empty string — defensive code checks for both: `if (!process.env.SECRET)`.

**Pitfall 3: Writing errors to `stdout` instead of `stderr`.**

`console.log` goes to stdout. Anything that is not intended output — validation errors, stack traces, warnings — belongs on stderr via `console.error`. This matters the moment someone pipes your script's output into another program or log aggregator. Mixing errors into stdout corrupts the data stream.

**Pitfall 4: Forgetting to call `process.exit` after writing an error.**

Writing to stderr is not enough. If you do not call `process.exit` with a non-zero code, Node will exit `0` when the event loop drains, telling the shell "everything was fine" even though you just printed an error. Shell scripts that call your program will silently continue instead of failing. Always pair an error message with `process.exit(nonZero)`.

**Pitfall 5: Calling `process.exit` when you have pending async work.**

`process.exit` is immediate and brutal. It kills the process before any pending promises resolve, before any open file handles flush, and before any cleanup callbacks run. If you are doing async work (L03 will cover this), exit only after that work is fully done — or use `process.exitCode = 1` to set the exit code that will be used when the event loop drains naturally, without forcing an immediate stop.

**Pitfall 6: Confusing `__dirname` with the current working directory.**

`__dirname` is the directory that contains the source file currently executing. The working directory (`process.cwd()`) is where you ran `node` from. They are often the same during development but diverge the moment someone installs and runs your tool from a different directory. If you need a path relative to your source file, use `__dirname`. If you need a path relative to where the user is standing, use `process.cwd()`. Confusing these two is a common source of "file not found" bugs in deployed code.

**Pitfall 7: `__dirname` does not exist in ESM.**

If you create a file with `.mjs` extension or set `"type": "module"` in `package.json`, you are in ESM mode. CommonJS globals like `__dirname` and `__filename` do not exist. The replacement is:

```js
import { fileURLToPath } from 'url';
import { dirname } from 'path';
const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);
```

This is verbose but correct. L02 covers the full story of CommonJS vs ESM.

**Pitfall 8: Installing Node globally without a version manager.**

A system-wide Node install means every project on your machine shares the same version. When one project needs Node 18 and another needs Node 22, you are stuck. Install a version manager first, always. It takes five minutes and saves hours of debugging mysterious version incompatibilities later.

---

## Terms used

**Runtime** — software that executes programs written in a language. Node is the runtime that executes JavaScript outside the browser. It provides the environment (memory management, I/O, timers) that code runs inside.

**V8** — Google's open-source JavaScript and WebAssembly engine, written in C++. It compiles JavaScript source code to machine code and manages the garbage-collected heap. Both Chrome and Node use V8.

**libuv** — a cross-platform C library that provides Node's event loop, thread pool, and asynchronous I/O. When Node opens a file or makes a network connection, libuv handles the OS-level work so V8 does not have to block.

**Process** — a running instance of a program, isolated by the OS with its own memory space, file descriptors, and environment. Each `node` invocation is one process.

**`process`** — the Node global object representing the current process. Contains `argv`, `env`, `stdin`, `stdout`, `stderr`, and `exit`.

**`process.argv`** — array of command-line arguments. `[0]` is the node binary path, `[1]` is the script path, `[2]` onward are user-supplied values.

**`process.env`** — object containing environment variables as string key-value pairs.

**`process.exit(code)`** — immediately terminates the Node process with the given integer exit code.

**Exit code** — an integer a process returns to the operating system when it finishes. `0` means success. Non-zero means failure. Shells and CI systems check this to decide whether to continue.

**Standard streams** — the three default I/O channels every process has: `stdin` (input), `stdout` (normal output), `stderr` (error output). They are streams — you can pipe, redirect, and filter them independently.

**REPL** — Read-Eval-Print Loop. An interactive prompt that evaluates JavaScript one expression at a time. Launched by running `node` with no arguments.

**`__dirname`** — CommonJS-only global. The absolute filesystem path to the directory containing the currently executing file.

**`__filename`** — CommonJS-only global. The absolute filesystem path of the currently executing file.

**`globalThis`** — the universal global object. In a browser it is `window`. In Node it is `global`. `globalThis` is the spec-defined name that works in both.

**`package.json`** — the manifest file for a Node project. Records name, version, dependencies, scripts, and engine requirements. Read by npm and other package managers.

**Version manager** — a tool (nvm, fnm, volta) that installs and switches between multiple Node versions on the same machine. Enables per-project version pinning.

**LTS (Long-Term Support)** — Node releases designated for extended maintenance. Even-numbered majors (18, 20, 22, …) become LTS. Prefer LTS for production work.

**CommonJS (CJS)** — the original Node module system. Uses `require()` to load modules and `module.exports` to expose them. Files are `.js` by default unless `package.json` says `"type": "module"`.

**ESM (ECMAScript Modules)** — the standard JavaScript module system introduced in the language specification. Uses `import` and `export`. Files end in `.mjs` or live in a package with `"type": "module"`.

---

## Going deeper

You have now covered the outermost shell of Node: what it is, how to install it safely, how to run code, and how to communicate with the OS through `process`. Every subsequent lesson builds on this foundation, assuming you can run a script, read arguments, check environment variables, and interpret exit codes.

The next piece to internalize is the module system. Node has two module systems — CommonJS and ESM — and they coexist in sometimes confusing ways. Understanding how `require` resolves a path, what `module.exports` really is, and how ESM's `import` differs is not optional background knowledge: it affects every line of code you write and every dependency you install.

**L02 — Modules: CommonJS and ESM** picks up exactly here. It will explain the resolution algorithm, show you how to author code that works in both systems, and walk through the interop traps (what happens when a CJS file tries to `require` an ESM module, and vice versa) that confuse engineers at every level. By the end of L02 you will be able to read any Node project's module structure and know exactly which system is in play and why.
