---
tags: [reading-codebases, codebase-navigation, tools, onboarding]
---

# Reading a Large Codebase Cold: Tools

> The staff engineer's instrument panel for cold landings — the handful of instruments that turn a hundred thousand lines into a navigable structure, and the ones that quietly lie to you if you trust them past their range.

The instruments here are not exotic. They are ripgrep, a language server, git, and the test runner — the same tools a junior has open. What separates the staff engineer is not the tool list but the *aim*: every one of these is pointed at a single question ("where does X happen / where would Y go?"), and each is reached for precisely when its strength matches the question and dropped the moment you hit its blind spot. You are not learning to use these tools. You are learning what each one *cannot* tell you, so you know when to switch.

Read this alongside [the concepts ladder](./concepts.md) — the tools are how you climb the rungs; the ladder is what you're climbing toward.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **The free map** (README, manifest, dir tree, config) | "What is this, how do I run it, where does it start, what do I ignore?" | First contact, before any source file — see [L02](./lessons/L02-reading-the-repo-map.md) |
| **Content search** (ripgrep / project-wide find) | "Where does this *string* appear?" — error text, route, config key, flag | You have a user-visible symptom or a literal to bridge from — [L03](./lessons/L03-search-as-navigation.md) |
| **Symbol search** (language server: go-to-def, find-references) | "Where is this *declared*, and everywhere it's called?" | You know the name and want structure, not every textual mention |
| **The trace** (editor go-to-def + back button) | "How does control get from the door to the thing I care about?" | You have an entry point and need the one load-bearing path — [L04](./lessons/L04-tracing-entry-points.md) |
| **The sketch** (paper / whiteboard / a text outline) | "What are the layers and where does the change *go*?" | The path outgrew your head; you need to point at a box — [L05](./lessons/L05-sketching-call-graph-layers.md) |
| **git archaeology** (blame, log, pickaxe) | "*Why* is it this way, and who introduced it?" | The code's *what* fails to explain its *why* — [L08](./lessons/L08-reading-git-history.md) |
| **The test suite** (the runner + the test files) | "What does this component actually do, and did I find the right spot?" | You need a trustworthy contract, or proof before you touch — [L07](./lessons/L07-tests-as-documentation.md) |

---

## Core tools, deeply

### Content search (ripgrep and project-wide find)

**What it is.** Full-text search across the working tree — a literal string or a regex, matched line by line, fast enough to feel instant on a 100k-line repo.

**How a staff engineer actually uses it.** The tutorial teaches you to search for a function name. The staff move is to search for the string a *human can see*: the exact error message on the screen, the route path `/api/checkout`, a config key, a feature-flag name, a button label. A visible string is the fastest known bridge from a symptom to the code, because it almost always appears verbatim right next to the logic that emits it. And the staff engineer never fires one broad query and scrolls a thousand hits — they *narrow*: restrict by file type, by path glob, by word boundary, by case. An over-broad search isn't a failed search, it's the first draft of a good one; you refine the query until the result set is small enough to read.

**One power move.** When you don't know the string, search for the *shape*. A regex for an outbound HTTP call, a decorator pattern, a route-registration idiom, or a specific function-call signature finds the *category* of thing you're hunting across the whole repo at once — turning "I don't know where the webhooks are sent" into a dozen exact locations.

**Blind spot.** Content search finds every *textual* mention of a name, indiscriminately: comments, unrelated similarly-named things, the definition tangled in with a hundred uses. It cannot tell a declaration from a call, and it goes blind the instant a name is *constructed* rather than written (string concatenation, reflection, code generation). When the question is "where is this defined and who calls it," grep is the wrong instrument — reach for the language server.

### Symbol search (the language server)

**What it is.** A background service that actually parses the code into a model of declarations and references, powering "go to definition," "find all references," and symbol lookup with an understanding of scope and type — not text.

**How a staff engineer actually uses it.** As the *movement verb* of tracing. Go-to-definition is how you descend one hop inward; the back button is how you climb out. Find-references is how you answer the gate question of any safe change — "if I touch this, what depends on it?" — with precision grep can't offer, because it distinguishes the real callers from the coincidental string matches.

**One power move.** Reverse the question. Instead of reading a function to see what it does, run find-references on it to see *who needs it* — the call sites tell you the function's real role in the system faster than its body does, and they reveal whether your intended change is local or blast-radius.

**Blind spot.** The language server only understands the language it indexes, and only when the project resolves. It goes dark across language boundaries (the SQL in a string, the template, the shell script, the other service in the monorepo), on dynamically-dispatched or reflection-based calls, and on any repo that won't build. In those gaps grep is *more* reliable, not less — which is exactly why you carry both.

### The trace (go-to-definition, disciplined)

**What it is.** Not a separate program — a *technique* built on the language server: following a single path of control inward from an entry point, one hop at a time, at deliberately controlled altitude.

**How a staff engineer actually uses it.** The discipline is following exactly one path and *skimming for shape*, not reading for comprehension. You open the handler, identify the handful of calls it makes, decide which one carries your behavior, descend into that one, and explicitly step *over* the rest. You hover high enough to see structure and drop low only on the single load-bearing function. The output is a linear narrative — "the request arrives here, which validates and calls this service, which loads this record and calls this calculator" — and it deliberately ignores the ninety percent of the code some *other* request would touch.

**One power move.** Know when to *stop descending*. The moment you've reached the layer where your change belongs, going deeper is wasted effort. The staff engineer treats "I've found the spot, I don't need to understand what's below it" as a win, not a gap.

**Blind spot.** A trace shows you *control* — the order calls happen — but not what the program is actually *doing*, which is moving and reshaping data. A perfectly traced path can leave you blind to *where a value goes wrong*. For that you switch axes and follow the data ([L06](./lessons/L06-following-the-data.md)), tracing a value forward through its transformations, or backward from a wrong output to where it was last right.

### git archaeology (blame, log, pickaxe)

**What it is.** The repository read as a layered document where the present source is only the top layer. `git blame` attaches every line to the commit that last changed it. `git log -S<string>` and `git log -G<regex>` — the pickaxe — find every commit that *added or removed* a piece of code. `git log -- <path>` (with `--follow` across renames) shows how one file evolved.

**How a staff engineer actually uses it.** As the antidote to "cleaning up" the one line holding production together. Code records *what*; it structurally cannot record *why this way and not the obvious simpler way*, or what bug the strange-looking line silently prevents. Before changing something you don't understand, the staff engineer blames the puzzling line to its commit, follows that commit out to its pull request and linked ticket, and reads the reasoning the code couldn't express. The pickaxe is how you find the change that *introduced* a behavior when you don't even know which file it lives in — you search history for the string, not the tree.

**One power move.** Pickaxe a behavior you can name but can't locate. `git log -S` on a distinctive literal from the buggy output jumps you straight to the commit that first added it — often with a message and a PR that explain the whole thing in one read, collapsing a day of tracing into a minute.

**Blind spot.** History is only as honest as the team's hygiene. A squashed "misc fixes" commit, a giant reformatting commit that blame points every line at, a big-bang import with no message — these erase the *why* you came for. Blame tells you the *last* change, which may be a rename or a whitespace pass, not the change that matters; you often have to blame *through* a commit to the one beneath it.

### The test suite (the only documentation that fails when it lies)

**What it is.** Both the test files and the runner that executes them. Prose docs rot silently; tests rot *loudly*, because a test that no longer describes the code fails. That makes the suite the most trustworthy documentation in the repo.

**How a staff engineer actually uses it.** As a shortcut past the implementation to the *contract*. The tests for a unit enumerate the inputs the authors cared about, the outputs they expected, and the edge cases they anticipated — what the code actually did on the last green build, not what the README aspires to. Test *setup* is the underused gift: the fixtures and arrange blocks show you exactly how to construct the state a unit needs, usually the hardest thing to reverse-engineer from production code. And the staff engineer reads the *absence* of a test as information — an untested branch is both a risk and a map of where the bugs live.

**One power move.** Use the suite as an active *probe*, not a passive reference. Run the one relevant test, confirm green, then deliberately *break* the code you suspect and watch that exact test go red. You've now *proven* you found the right spot — before changing a single line for real.

**Blind spot.** Tests describe behavior the authors *thought to check*. They are silent on everything untested, they can be green while wrong (testing the mock, not the system), and integration gaps hide precisely in the seams between well-tested units. A green suite is evidence, not a guarantee.

---

## Choosing under pressure

**"There's an error message on the screen and I have no idea where it comes from."**
Content search for the exact error string, first — it is the shortest bridge from symptom to source. From the hit, trace inward. Only reach for the language server once you're standing on a symbol.

**"I need to change how a field is computed and I'm terrified of breaking something downstream."**
Language server find-references on the field's reads and writes, first — you need the precise dependency set, not textual mentions. Then follow the data ([L06](./lessons/L06-following-the-data.md)) to see its shape at each boundary. Confirm with the test that covers the computation before you touch it.

**"This line looks wrong / pointless and I want to delete it."**
git archaeology, first — always. Blame it to its commit, read the PR and ticket. The line that looks pointless is the one most likely to be silently preventing a production bug. The code can't tell you why it exists; the history can.

**"I have to land in this 100k-line repo and find where a feature plugs in, today."**
No single tool — *triangulate* ([L09](./lessons/L09-finding-the-insertion-point.md)). Search to a foothold, trace inward to see how control reaches the area, follow the data to the boundary the change touches, confirm with a test, check history for who owns it. Speed comes from several cheap signals pointing at the same small region, not from one decisive read.

---

## Setup that pays rent

The staff move is that the incident is not the time to add the instrument. You configure the panel *before* you need it, on day one of a new repo, so that when the question arrives the tools are already aimed.

- **Get the language server actually resolving.** A repo that won't build gives you grep and nothing else. Install dependencies, generate whatever the build generates, and confirm go-to-definition and find-references work *before* you need to trace under deadline — half of "the tools don't work here" is an unconfigured index.
- **Learn the repo's run/test commands from the manifest first.** The `package.json` scripts, the `Makefile`, the `pyproject.toml` entries — these tell you how to run one test in isolation, which is the whole basis of the break-it-and-watch-it-fail probe. Find the single-test invocation before you need it.
- **Pre-narrow your search reflexes to this repo.** Know which directories are vendored dependencies (`node_modules`, `vendor/`, `site-packages`) and which are generated output (build dirs, compiled protobufs), and set your search tool to skip them by default. Every afternoon lost reading code no human on the team wrote traces back to a search that didn't exclude the noise.
- **Capture the free map as a durable artifact, not a mental note.** The one-page orientation from [L02](./lessons/L02-reading-the-repo-map.md) — language, run/test commands, top-level layout, entry points, what to ignore — is worth writing down the first time, because the second cold landing (yours or a teammate's) starts from your map instead of from zero. This is the seam into [L10](./lessons/L10-durable-maps-and-teaching.md): the map you keep is the incident you prevent.
- **Know where the entry points are before there's a fire.** The `main`, the route registrations, the CLI command table, the queue subscribers — finding the doors during calm is what lets you trace inward the instant something breaks, instead of hunting for the door while the pager goes off.

---

## See also

- [./concepts.md](./concepts.md) — the ten-rung ladder these tools serve
- [./debug.md](./debug.md) — the staff-level playbook for when a cold read goes wrong
- [../debugging/_index.md](../debugging/_index.md) — the general debugging discipline these navigation tools feed into
- [../git-workflow/_index.md](../git-workflow/_index.md) — deeper on the version-control archaeology behind [L08](./lessons/L08-reading-git-history.md)
- [../staff-level-thinking/_index.md](../staff-level-thinking/_index.md) — the ruthless-scoping judgment that makes triangulation fast
