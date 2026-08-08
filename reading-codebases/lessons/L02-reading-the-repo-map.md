# Lesson 2 — Reading the Map the Repo Already Gives You

> **Before you open a single source file**: the README, package manifest, directory layout, and entry points form a complete orientation map — learn to read that map first and you'll know exactly which door to open.

**Tier:** Beginner  ·  **Lesson handle:** A one-page repo orientation: language/framework, build/test/run commands from manifest scripts, the top-level directory map, the entry points, and the dirs to ignore (deps/generated).

---

## Intuition

Imagine you walk into an unfamiliar office building for the first time. You have a meeting in twenty minutes and no idea where to go. Two options are in front of you.

Option A: you start at the ground floor, open the first door you see, and try to learn the building by wandering through every room in sequence. Maybe you'll find the right conference room. Probably you'll get lost in a maintenance corridor, disturb someone's lunch, and arrive late and disoriented.

Option B: you look at the lobby directory — the backlit board near the entrance that says "Finance: 4th floor, Engineering: 6th floor, Facilities: Basement." You read the floor signs in the elevator. You notice the "Staff Only" door near the loading dock. By the time you step out on the sixth floor, you know where you are, roughly who's around, and which doors you shouldn't waste time trying to open.

A codebase has exactly this structure. The lobby directory is the README and the prose docs. The floor signs are the top-level directory names. The "Staff Only" doors are the dependency and build-output folders — `node_modules`, `vendor`, `dist`, `build` — which contain thousands of files that have nothing to do with the code the team actually wrote. The building directory is the package manifest, which tells you what kind of organization this is, what services it depends on, and exactly how to start the heat or turn the lights on.

The mistake most engineers make on their first day in an unfamiliar repo is the same mistake the lost visitor makes: they start wandering. They open a file that looked interesting, follow a rabbit trail into a dependency, then surface thirty minutes later knowing one function well and the rest of the system not at all. This lesson is about doing the opposite — spending the first fifteen minutes reading nothing but maps, so that every file you open after that is a deliberate descent into a room you already know exists.

---

## What's actually happening

### README, CONTRIBUTING, AGENTS, and other prose files

The README is the team's handshake with the outside world. It is usually the single best answer to the question "what does this thing do?" and it often contains the vocabulary the team uses to talk about the system — the words they'll use in commit messages, pull request titles, and variable names. That vocabulary matters because, once you finish this lesson and move to search-based navigation in rung 3, you will be searching in their words, not your guesses.

Read the README for orientation, not for instruction-following. You want three things: what the system is in one or two sentences, what the major named parts are, and any non-obvious domain terms. If the README says "the Ingestion Pipeline feeds the Enrichment Service which feeds the Query Layer," you now have three named things you can search for. You didn't have those words five minutes ago.

CONTRIBUTING.md tells you the team's conventions for working on the codebase — branching strategy, code style, where tests live, how to get a local environment running. It is especially useful on day one because it encodes tribal knowledge that the team has already decided to write down, which means it tends to be accurate. Read it for the setup section and the "project structure" section if one exists, and skim the rest unless you're about to submit a change.

AGENTS.md (or a similarly named file) appears in some repositories that have been set up for AI-assisted development. It describes how automated agents are expected to interact with the codebase, which files or sections are off-limits, and sometimes contains the clearest high-level architectural description the team ever wrote — because agents need unambiguous direction in a way that human readers sometimes don't. If it exists, read it early.

Other prose files to notice: a `docs/` directory often contains architecture docs, ADRs, runbooks, or onboarding guides. An `architecture.md` or `OVERVIEW.md` at the root is gold. Even a single paragraph from any of these is worth more than five minutes of source-file wandering, because prose is where authors explain intent, not just mechanics.

One important caveat: treat all prose as potentially stale. Documentation drifts. The README might say the server runs on port 8080 when it now runs on 9000. It might describe a module called "the Processor" that was renamed to "the Worker" six months ago. Take prose as a starting vocabulary and orientation, not as ground truth. The manifest and the code are what's real. The prose is a map drawn by someone who may not have updated it since the last time the terrain changed.

### Directory layout as architecture

Once you've read the prose, look at the top-level directory listing. Do not open anything yet. Just read the names.

Top-level directory names are the team's informal architecture diagram. They chose those names deliberately, and the names usually correspond to the major conceptual divisions of the system. A directory called `api/` and a directory called `worker/` tells you there are at least two distinct processes. A directory called `packages/` or `apps/` tells you this is a monorepo — multiple distinct packages or applications living in a single repository. A directory called `internal/` in a Go project tells you that code is not meant to be imported by external consumers.

Common patterns are worth recognizing:

A flat-ish layout with directories like `controllers/`, `models/`, `services/`, and `utils/` is a layered-by-role structure — common in frameworks like Rails, Django, and many Express codebases. The directories name what each file does, not what feature it belongs to.

A layout with directories like `auth/`, `billing/`, `notifications/`, and `users/` is a feature-by-domain structure. The directories name the problem area, and each directory contains its own models, services, and controllers together.

A monorepo with `apps/web`, `apps/mobile`, `apps/api`, and `packages/ui`, `packages/db`, `packages/shared` is a workspace structure. Multiple deployable artifacts share common libraries. Each `apps/` entry is its own entry point; each `packages/` entry is a library consumed by one or more apps.

None of these patterns is "correct" — they're conventions that tell you how the team thinks about the system. What matters is that you recognize which one you're in and adjust your navigation accordingly. In a feature-by-domain repo, if you're looking for the billing logic you go straight to `billing/`. In a layered-by-role repo, you'll find billing in `services/billing.ts` or similar.

Directories to notice even if you won't explore them:

- `scripts/` or `tools/` — often contains one-off automation, database seed scripts, deployment helpers. Not business logic, but sometimes useful for understanding what operations the system supports.
- `migrations/` — database schema migrations. Extremely useful later for understanding the data model's history, but not needed for orientation.
- `config/` or `configs/` — environment configuration. Tells you what external services this system talks to.
- `test/` or `tests/` or `__tests__/` or `spec/` — test files. You'll use these heavily in rung 7; for now just note where they live.

### The package manifest as the richest map

If there is one file you should read in full on day one, it is the package manifest. Every mature language ecosystem has one, and they all serve the same purpose: they declare what the project is, what it depends on, and how to operate it.

In a JavaScript or TypeScript project, this is `package.json`. In a Go project, `go.mod`. In a Python project, `pyproject.toml` or `setup.py` or `requirements.txt` (or some combination). In a Java project, `pom.xml` for Maven or `build.gradle` for Gradle. In a .NET project, the `.csproj` file. In a Rust project, `Cargo.toml`. In a Ruby project, the `Gemfile`. There are others.

Don't be intimidated if you've never worked in that language before — the manifest is often the most readable file in the entire repo. It's structured, declarative, and written to be understood by both humans and tools.

What to extract from the manifest:

**Language and framework.** The manifest typically lists the language version or runtime version. The dependencies section will tell you immediately whether this is a React app, a Django app, a Spring Boot service, a Rails app, a FastAPI service, or something else. You don't need to read every dependency — just scan the top-level dependencies for the one or two framework names that give the project its shape.

**Defined scripts.** This is the most underused part of the manifest for people new to a codebase. Most manifests in most ecosystems allow the team to define named commands: how to start the development server, how to run tests, how to build for production, how to run a database migration, how to run a linter. In a JavaScript project these are in the `scripts` section of `package.json`. In other languages they may be in a `Makefile`, a `justfile`, or documented in a `scripts/` directory. These named commands are the canonical way to operate the project. They encode the team's intentions — not "here's a command that might work" but "here is exactly what we run." Read every script name and its command. You now know how to run the tests, how to start the server, and what the build produces.

**Dependencies as context.** You don't need to understand every dependency, but knowing the major ones recontextualizes everything you'll read later. If you see a database ORM in the dependencies, you know the data layer will use its patterns. If you see a message queue client, you know there are asynchronous workers somewhere. If you see an HTTP client for a specific third-party service, you know this system integrates with that service. The dependency list is a character sheet for the system.

**Workspaces.** In a monorepo, the manifest often lists the workspace packages — either inline or by glob pattern. This is your map to all the sub-packages and their relative paths.

```json
{
  "name": "acme-api",
  "scripts": {
    "dev": "node --watch src/server.js",
    "test": "jest --coverage",
    "build": "tsc -p tsconfig.json",
    "migrate": "knex migrate:latest",
    "lint": "eslint src --ext .ts"
  },
  "dependencies": {
    "express": "^4.19.2",
    "knex": "^3.1.0",
    "pg": "^8.11.5"
  }
}
```
*A manifest's `scripts` and `dependencies` in one glance: how to run/test/build/migrate this project, and that it's an Express + Knex + Postgres service.*

### Entry points

Once you know the top-level layout and the manifest, your next job is to find where execution starts. This is different in every kind of project, and there are often several entry points rather than one.

**Server entry point.** A web service typically has a file that imports the framework, creates the application object, registers routes (either directly or by importing a route file), and starts listening. In an Express app this might be `server.js` or `app.js`. In a Django app the equivalent is `wsgi.py` and `urls.py`. In a Go service it might be `cmd/api/main.go`. You don't need to read it line by line — you're looking for the list of routes or the place where routes are registered. That list tells you every "front door" the service offers.

**Worker / consumer entry point.** Many systems have asynchronous workers that consume from a queue or respond to events. These are separate entry points with separate process lifecycles. Look for files with names like `worker.js`, `consumer.py`, `job_runner.go`, or directories called `workers/` or `jobs/`. A worker's entry point typically shows you what events or queue messages it handles — which is the equivalent of the route table for asynchronous work.

**CLI entry point.** Command-line tools have a command table — usually a list of subcommands, each mapped to a handler. A `cmd/` directory with one subdirectory per command is a Go convention. A `commands/` directory is common in Python click or argparse apps. The command table is as important as the route table for tools.

**Scheduled jobs.** Some systems have cron-like scheduled jobs, often in a file called `scheduler.py` or `cron.js` or `scheduled_tasks.go`. The schedule definition is the entry point — it tells you what the system does autonomously, without external triggering.

You rarely need to read any of these entry points deeply at this stage. You're mapping, not reading. What you want from an entry point is: what are the names of the doors, and roughly where do they go?

### What to ignore

Knowing what not to read is as important as knowing what to read, and it is systematically underappreciated. An average JavaScript project might have fifty thousand files in `node_modules/`. An average Go project's `vendor/` directory contains every transitive dependency. A Python project's `site-packages/` within a virtual environment is the same. These files were not written by the team. They are not the codebase. Opening them is the equivalent of the lost-in-the-office-building visitor accidentally walking into the building next door.

Directories to mark as off-limits immediately:

- `node_modules/` — Node.js dependencies. Never read these as source.
- `vendor/` — vendored dependencies in Go, PHP, Ruby, and others. Not your code.
- `site-packages/` or the virtual environment directory (often `venv/`, `.venv/`, `env/`) — Python dependencies.
- `dist/`, `build/`, `out/`, `.next/`, `target/` — build output. These are the compiled or bundled artifacts, not the source. Reading `dist/main.js` when the source is in `src/` is like reading a printed book to find out what the author's original manuscript said.
- Generated code — protobuf-compiled files, ORM-generated schema classes, GraphQL-generated types, codegen output. These files often have a comment at the top saying "DO NOT EDIT — this file is generated." Believe it. The interesting thing is the `.proto` file or the schema definition that the generator consumed, not the generated output.
- Some migration files — `migrations/` in many frameworks contains hundreds of auto-generated database schema steps. You'll want to glance at the most recent ones eventually to understand the current shape of the data, but they're not orientation reading.

A quick way to distinguish first-party from vendored code: first-party code has the repo's own package names in its imports and module declarations. Vendored code imports from external package names. When in doubt, check whether the file path sits inside a directory that's listed in `.gitignore` — if it is, it was probably generated or installed, not written.

---

## The workflow (copy this)

Follow these steps in order every time you land in an unfamiliar repo. The whole process takes ten to twenty minutes. Do not skip steps, and do not descend into source files until step 6.

1. **Read the README.** Extract: what the system is in one or two sentences, the major named parts, and any domain vocabulary. Note anything that seems like it might be stale. Time box: five minutes maximum.

2. **Check for CONTRIBUTING.md, AGENTS.md, docs/.** Read any "project structure" or "architecture" sections. Note the setup instructions even if you don't run them yet. Time box: three minutes, skip if absent.

3. **Open the package manifest.** Identify: the language and framework, the major dependencies, and every defined script. Write down the build, test, and run commands. Note any workspace declarations. Time box: five minutes.

4. **List the top-level directories.** For each directory, write one-phrase description: what it contains. Do not open any files. Identify which pattern you're in (feature-by-domain, layered-by-role, monorepo, etc.). Mark the directories you will ignore (deps, build output, generated).

5. **Find the entry points.** Look for server bootstrap, route registration, CLI command table, worker/queue consumer, and scheduler. Write down the file name and the list of doors it names. You are not reading the handlers — just naming the doors.

6. **Produce the artifact.** Fill in the one-page orientation template (below). Everything you need to fill it in came from steps 1–5.

---

## Produce the artifact

Copy this template into a scratch file, a notes app, or a comment in your editor. Fill it in during steps 1–6 above. This is your one-page orientation — the deliverable for this lesson.

```markdown
## Repo Orientation — [repo name] — [date]

### What it is
[One or two sentences from the README. What does this system do?]

### Language & framework
- Language: [e.g. TypeScript, Go, Python 3.x]
- Framework: [e.g. Express, Gin, FastAPI, Rails, Django]
- Runtime / build tool: [e.g. Node 20, Go 1.22 toolchain, uv/pip]

### How to operate it (from manifest scripts)
- Run dev server:   [command from scripts/Makefile]
- Run tests:        [command]
- Build:            [command]
- Lint / typecheck: [command, if defined]
- Other notable:    [migrations, seed, codegen, deploy, etc.]

### Top-level directory map
| Directory        | What's in it                      | Read? |
|------------------|-----------------------------------|-------|
| src/ or app/     | [first-party source]              | Yes   |
| packages/        | [monorepo sub-packages]           | Yes   |
| docs/            | [architecture docs, ADRs]         | Yes   |
| scripts/         | [one-off automation]              | Maybe |
| node_modules/    | JS dependencies                   | NO    |
| dist/ or build/  | build output                      | NO    |
| [generated dir]  | generated code (proto, codegen)   | NO    |

### Entry points
| Type              | File path                   | What it names                  |
|-------------------|-----------------------------|--------------------------------|
| HTTP server       | [path]                      | [route prefixes or file]       |
| Worker / consumer | [path or "none found"]      | [queue names or event types]   |
| CLI               | [path or "none found"]      | [subcommand names]             |
| Scheduler         | [path or "none found"]      | [job names]                    |

### Named parts (team vocabulary)
[List 3–8 names from the README and CONTRIBUTING that the team uses for major concepts,
 services, or components. These are your search terms for rung 3.]
- 
- 
- 

### Open questions
[Things the map didn't answer. Things that seemed stale or contradictory.
 These become your first searches in rung 3.]
- 
- 
```

Fill in every row. Leave no row blank — if you couldn't find the answer, write "not found" or "unclear." Blank rows are a sign you skipped a step.

---

## Pitfalls

**Pitfall 1: Trusting a stale README as gospel.**
The tell: the README describes a component, command, or configuration that doesn't match what you find in the manifest or in the directory structure. The setup instructions reference a script that doesn't exist; the architecture diagram mentions a service that has been absorbed or renamed.
Fix: treat the README as orientation and vocabulary, not as ground truth. When the README and the manifest disagree, the manifest is right — it's what the toolchain actually reads. When prose and code disagree, code is right. Note the discrepancy in your "open questions" rather than letting it confuse your mental model.

**Pitfall 2: Reading dependency source by accident.**
The tell: you opened a file that seemed relevant, followed an import, and are now looking at code with a different package prefix and no familiar context — the file path contains `node_modules/`, `vendor/`, or a virtual environment directory, or the file has a "generated" header comment.
Fix: check the file path before reading anything. If the path passes through a dependency directory, close the file immediately. You can always look up a library's behavior in its own documentation — you don't need to read its source to understand how to use it. If your editor or search tool is returning results from dependency directories, configure it to exclude them (most editors let you mark folders as excluded from search and indexing).

**Pitfall 3: Missing that scripts encode the real build.**
The tell: you try to run the project by guessing (`python app.py`, `node index.js`) instead of reading the manifest, and either it doesn't work, or it works but you ran the wrong thing — the dev server instead of the test suite, or the production build instead of the hot-reload watcher.
Fix: always read the manifest scripts before running anything. The scripts section is a contract the team maintains — it's how they start and test their own code. If you run the scripts as defined and they don't work, that's a meaningful signal (and an open question). If you bypass them and something doesn't work, you have no idea whether you're running things correctly.

**Pitfall 4: Assuming one entry point when there are several.**
The tell: you found the HTTP server's entry point, oriented your entire mental model around that, and are confused for days before discovering that half the system's behavior is driven by background workers processing a message queue — or that there's a separate CLI used by the ops team to manage data.
Fix: actively look for all four entry point types — HTTP, worker/consumer, CLI, scheduler. Check the manifest scripts again: each `start:*` or `run:*` script often corresponds to a separate process. In a monorepo, each app in `apps/` is its own entry point family. Your orientation isn't complete until you've accounted for all of them.

**Pitfall 5: Skipping the manifest.**
The tell: you read the README, looked at the directory layout, started opening source files — but never opened `package.json` or `go.mod` or `pyproject.toml`. You don't know the framework. You're guessing at how to run things. You later discover the build involves a code generation step you didn't know about.
Fix: the manifest is not optional. It takes five minutes to read and gives you more signal-per-minute than almost any other file in the repo. Make it a deliberate step, not an afterthought. In a monorepo, read the root manifest and then the manifest for the specific app or package you're most interested in.

**Pitfall 6: Not writing things down.**
The tell: you did the orientation mentally, felt like you understood things, started exploring — and fifteen minutes later you're not sure which directory was which, can't remember the test command, and can't recall the named parts you wanted to search for.
Fix: fill in the artifact template. The act of writing forces you to name things precisely, which catches vagueness. The written artifact also serves as your orientation reference for the rest of the session and for anyone you'd explain the codebase to later. A mental walk-through evaporates; a written map persists.

---

## Terms used

- **README** — the prose file at the repository root that describes what the system is, how to set it up, and the team's vocabulary for its major parts. The starting point for orientation, but potentially stale.

- **package manifest** — the file that declares the project's language, framework, dependencies, and runnable scripts. Examples include `package.json` (JavaScript/TypeScript), `go.mod` (Go), `pyproject.toml` (Python), `pom.xml` (Java/Maven), `build.gradle` (Java/Gradle), `.csproj` (.NET), `Cargo.toml` (Rust), and `Gemfile` (Ruby). The manifest is maintained by the toolchain and stays accurate in ways that prose documentation often doesn't.

- **scripts** — the named commands defined in a manifest (or in a `Makefile` or `justfile`) for building, testing, running, linting, and other operations. Reading the scripts tells you exactly how the team operates the project; they encode intent in a way that ad-hoc guessing does not.

- **entry point** — a place where execution begins. A program can have multiple entry points: an HTTP server that registers routes, a background worker that consumes a queue, a CLI with a command table, and a scheduler that runs jobs on a timer are all entry points that deserve to be found and mapped during orientation.

- **monorepo** — a single repository that contains multiple distinct packages or applications, typically organized under `packages/` or `apps/` directories. In a monorepo there is often a root manifest that declares workspaces and shared tooling, plus individual manifests for each package or app.

- **first-party code** — code written and maintained by the team in this repository, as opposed to third-party dependencies. When you're orienting, you want to read first-party code. The distinction is usually clear from the file path.

- **vendored / dependency code** — third-party library code that has been installed or copied into the repository (in `node_modules/`, `vendor/`, `site-packages/`, or similar). This code is not maintained by the team and should not be read as source during orientation.

- **generated code** — files produced automatically by a build tool, compiler, or code generator rather than written by hand. Common examples include protobuf-compiled output, GraphQL schema types, ORM schema classes, and migration files. Generated files often carry a "DO NOT EDIT" comment. Reading them to understand the system is misleading — read the source definition (the `.proto` file, the GraphQL schema, the ORM model) instead.

- **coarse map** — a rough, high-level picture of a system's parts and how it starts. The goal of a rung 2 orientation is to produce a coarse map — not deep understanding, just enough structure to navigate deliberately.

- **CONTRIBUTING / AGENTS** — prose files alongside the README that describe contributor conventions and automated-agent interaction rules respectively. Both often contain architectural descriptions more precise than the main README.

- **drift** — the gradual divergence of documentation from the code it describes. READMEs and architecture docs drift over time as code changes but the prose is not updated. Recognizing drift — noticing when the map doesn't match the terrain — is an important orientation skill.

---

## Going deeper

**Read:** Once you have the one-page orientation, scan any architecture docs or ADRs in the `docs/` directory. Even a single ADR can save hours by explaining a decision that would otherwise look inexplicable.

**Practice:** Take a mid-sized open-source repository you've never looked at before — something with at least a few thousand lines across multiple directories. Do a full rung 2 orientation in twenty minutes. Fill in the artifact template completely. Then assess: how accurate was your map? What did source exploration confirm or contradict?

**Bridge to rung 3:** You now have a coarse map and, crucially, the team's vocabulary — the words they used in the README, in their directory names, in their script names, and in their entry points. Rung 3 is about making search your primary navigation verb. The words you wrote down in the "Named parts" section of your orientation template are your first search terms. When a bug report or a feature request arrives, the question becomes: which of these named parts is involved, and what string do I search for to jump to it? Rung 3 shows you how to answer that question precisely and fast.

If you skipped any section of this lesson because it felt like overhead, go back and do the orientation again on a different repo. The discipline of reading the map before wandering pays compound interest: every subsequent hour you spend in that codebase is faster, more directed, and less likely to end in a dead end.
