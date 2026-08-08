# Rung 7 — Fit It to the System

> **A correct change that doesn't belong is still a defect — just one that shows up a year later, in someone else's diff.**

**Tier:** Advanced  ·  **Lesson handle:** Take a generated change and produce a fit-to-system pass: identify every place it diverges from your architecture or conventions, refactor it to belong, and write a short before/after note on what the un-hardened version would have cost the codebase if merged as-is — plus one change to the codebase or its context files that would make the next generation fit better.

---

## Intuition

Imagine hiring a brilliant translator who has never read the rest of the book. Hand them chapter fourteen and they'll produce fluent, grammatically correct prose. It just won't sound like chapter thirteen. The protagonist's voice will drift. A character who was sardonic will read as merely blunt. Nothing is *wrong*, sentence by sentence — every sentence would pass a copy edit. But stack twenty such chapters and you don't have a book anymore. You have twenty competent short stories wearing one cover.

That is what a coding assistant does to your codebase, chapter after chapter, unless you stop it.

Every rung before this one asked whether the generated change is defensible on its own terms: does it work, is it efficient, is it readable, does it fail safely. Those are chapter-level questions. This rung asks the book-level question: does this chapter belong in this book? The model answering your prompt saw a window — the file you pasted, maybe its immediate neighbors, whatever fit in context. It did not see your layering rules, your existing `dateRange` utility three directories over, the reason you standardized on one HTTP client after the second one caused an incident, or the naming convention that makes your codebase skimmable at 2am. It cannot see what it cannot see, so it produces a LOCAL OPTIMUM: a solution that is reasonable in isolation and disconnected from the whole. That isn't a flaw in the model. It's what happens whenever you solve a windowed problem — a contractor who's shown one room will build a beautiful room, wired on a circuit the rest of the house doesn't use.

Left alone, local optima don't fail loudly. They fail by accumulation. Reviewing rungs 3 through 6 catches the change that's broken, slow, unreadable, or unsafe. None of them catch the change that is all four of correct, fast, clean, and safe — while also being the third date-formatting approach in a codebase that already had two. That's the trap: this defect is invisible to every review lens except the one built to look for it, which is this one.

Notice what this reframes. The staff-level review question up to now has been "is this change correct?" This rung's question is different in kind, not just in degree: "does this change belong?" Belonging is not something the model can self-assess, because belonging is relative to a system it never saw whole. Only you — the person who holds the architecture, the history, and the conventions in your head — can answer it. That is what makes this rung yours to own, not a prompt-engineering problem to delegate back to the tool.

This is also why the discipline described here is closer to editing than to reviewing. A copy editor doesn't just flag the sentence that's grammatically wrong; a good developmental editor rewrites the competent-but-generic draft so it sounds like it belongs in the book that contains it. That's a more active stance than "approve or request changes." You are expected to reach in and make the change fit, not just point at where it doesn't.

## What's Actually Happening

### The model's window is not your system

A coding assistant reasons over what's in its context: the prompt, the pasted file, maybe a few imports it followed. It does not have your architecture diagram, your ADRs, or the tribal memory of why the payments module never talks to the database directly. So when it needs a capability, it does the only thing available to it — it invents one, right there, in the file it can see. This is not carelessness. It is the mathematically correct response to an incomplete picture. The fix is not a smarter model; it's recognizing that YOU hold the missing context, which makes this hardening step structurally yours and no one else's.

### Reimplementation: the quiet duplicate

The most common failure mode is the model rebuilding something you already have because it couldn't see yours. A retry-with-backoff helper. A currency formatter. A pagination cursor parser. Each rebuild is individually fine — often even well-written — and collectively it means your codebase now teaches two lessons where it used to teach one. The next engineer who needs retry logic finds both, can't tell which is canonical, and either picks wrong or writes a third.

### Layer violations: reaching through the walls

Architectures encode decisions about *where things are allowed to happen* — the controller doesn't touch the database, the UI doesn't hold business rules, the worker doesn't import the web framework. A model handed a controller file and asked to "add a lookup" will often just add the database call right there, because from its vantage point that's the shortest path to a working answer and it has no way of knowing a repository layer exists two folders away. The code runs. The test passes. The layering is now broken, and every future change to that controller has to reckon with a database dependency that was never supposed to be there.

```mermaid
flowchart TD
    A["Controller receives request"] --> B{"Path the generated code takes"}
    B -->|"model's local optimum"| C["Controller queries DB directly"]
    B -->|"existing layering"| D["Controller calls Service"]
    D --> E["Service calls Repository"]
    E --> F["Repository queries DB"]
```

*The model's shortest path skips layers it never saw in its context window; the existing architecture routes around them on purpose.*

### Convention drift: a third of everything

Error handling, state management, date libraries, logging format, naming style — every one of these is a place your team already made a choice, often after an expensive lesson. A model with no visibility into that choice will make its own, locally reasonable, choice instead. One generated PR isn't going to sink a convention. A year of unhardened generated PRs will — and the cost isn't a single bad file, it's a codebase where no single pattern can be trusted to hold, which makes every future read slower and every future generation worse, because now the model's own training window is polluted with your inconsistency.

### Naming that reveals the seam

Even when structure and dependencies are all correct, names are often the first tell that a chunk of code was airlifted in rather than grown in place. `userInfo` next to `userProfile` next to `userMeta` all describing the same concept is a readable fossil record of "wrote this without checking what's already called." Naming misalignment is cheap to fix and easy to skip, which is exactly why it's worth deliberately checking rather than assuming you'd notice. The same pattern shows up one layer down, in dependencies: a model asked to parse a date, validate a schema, or manage a small piece of state will often reach for a library it knows well without checking whether your `package.json` already covers the need. The new dependency compiles, works, and quietly adds itself to your attack surface, your bundle size, and your upgrade burden — permanently, for a capability you already had. It is the easiest divergence to miss precisely because it looks like ordinary, competent code; the only tell is a manifest diff that should raise a question nobody asked: don't we already do this?

### Why passive acceptance is the expensive path

AI makes generating working code nearly free. It does not make FITTING code free — that still costs a human a few minutes of comparison and a small refactor. Those two costs used to be bundled: writing the code and understanding the system were the same act, done by the same person, at the same time. Generation unbundles them, and the unbundling creates a real temptation to skip the second cost because the first one already produced something that runs. Skipped enough times, across enough PRs, across a team, across a year, that skipped cost becomes the dominant expense of AI-assisted development — not any single incident, but the slow loss of a codebase's legibility.

### The compounding upside: a coherent system generates better code

This cuts the other way too, and it's worth holding onto so this rung doesn't read as pure defense. A codebase that is consistent, well-layered, and has one obvious way to do each common thing gives the model a better window to reason from. If the file it's editing already shows the retry pattern, the error-handling convention, and the naming scheme you use, the model's own draft will tend to match them — not because it understands your architecture, but because it's imitating what's right in front of it. Investing in the system's coherence is not separate from working with AI well; it is the highest-leverage way to raise the floor on every future generation, including the ones you haven't asked for yet.

## The Workflow (copy this)

1. **Read the change with the system in mind, not the diff in mind.** Before judging the code on its own terms, ask where in the architecture this change lands — which layer, which module boundary, which existing abstraction it should be touching. Do this before you read a single line closely; it sets the frame everything else gets checked against.

2. **Search for an existing equivalent before trusting the new one.** For every new utility, helper, or pattern introduced, spend the two minutes to grep for something that already does this. Assume duplication until you've checked, not the reverse — the burden of proof is on "this is genuinely new," not on "this might already exist."

3. **Trace the dependency direction, not just the logic.** Does this change call something it shouldn't be allowed to call directly — a lower layer reaching up, or a boundary being crossed that your architecture says should stay closed? Layer violations are invisible if you only read for correctness, because the code that crosses the boundary is usually correct code.

4. **Diff the conventions, not just the behavior.** Compare error handling, naming, date/time handling, logging, and dependency choices against the nearest existing file doing something similar. Flag every place the new code picked its own way instead of the established way, even when its own way is perfectly reasonable taken alone.

5. **Check the dependency manifest, not just the source.** A new import in `package.json` or its equivalent is a five-second check that catches an entire category of redundant-dependency drift before it ever needs a refactor.

6. **Refactor to belong before you refactor for elegance.** Redirect duplicated logic to the existing utility. Move the misplaced call to the correct layer. Rename to match the local vocabulary. Drop the redundant dependency the codebase already makes unnecessary. Do this before any other cleanup pass, not after — elegance improvements on code that doesn't belong yet are wasted effort.

7. **Write the before/after cost note.** One or two sentences: what would this change have cost the codebase if merged unhardened — a third pattern, a broken layer boundary, a duplicate utility someone finds and trusts by accident six months from now.

8. **Name one improvement to the system's legibility, not just the diff.** Was there a missing README section, an undocumented convention, an abstraction that exists but isn't discoverable? Propose the one change — to code or to context files — that would have let the next generation get this right without your intervention.

9. **Only then apply the rungs below this one.** Fit-to-system is not a substitute for correctness, efficiency, readability, or safety review — it's an additional lens, applied with the others, not instead of them.

## Produce the Artifact

```
## Fit-to-System Pass

**Change:** <one line describing what was generated>
**Landing zone:** <which layer/module/boundary this touches, per your architecture>

### Divergence checklist
- [ ] Duplicated existing utility/abstraction: ______________________ (found equivalent at: ______)
- [ ] Wrong layer / crossed a boundary it shouldn't have: ____________
- [ ] Foreign pattern (error handling / state / logging / date-time / etc.): ____
- [ ] Redundant dependency introduced (codebase already covers this via): ____
- [ ] Off-convention naming: ______________________ (local term should be: ______)

### Refactor applied
<what you changed to make it belong — redirected calls, renamed, collapsed duplicates, re-layered>

### Cost note (if merged as generated, unhardened)
<1-3 sentences: what this would have cost the codebase — a third pattern established,
a layer boundary broken for future changes to route around, a duplicate someone
finds and trusts later>

### One change for next time
<a codebase change or a context-file addition — e.g. an AGENTS.md line naming the
canonical utility, a lint rule, a moved file — that would help the next generation
land here correctly without this manual pass>
```

## Pitfalls

**Pitfall 1: Reviewing the diff as if it arrived from a teammate who read the whole codebase**

The tell: you check correctness, style, and safety, approve, and only later — in an unrelated PR — discover there were already two retry helpers, because nobody asked "does something like this already exist?" on this one.

Fix: make the duplication search a mandatory, separate step before approval, not an incidental thought. If you don't grep for it, assume it exists somewhere you haven't looked.

---

**Pitfall 2: Treating "it doesn't cross any layer in an obviously broken way" as sufficient**

The tell: you check that the change doesn't call something forbidden by name, but you don't check the *direction* of a new dependency it introduces — a shared module now importing something upstream of it, quietly, through an indirect path.

Fix: trace dependency direction explicitly, the same way you'd trace execution order in a correctness review. Ask "could this change import something further down the stack than it's imports currently go?" not just "does this call the database directly?"

---

**Pitfall 3: Fixing the convention drift you notice and missing the one you don't**

The tell: you catch the third date library because it's an obvious new import, but you miss the subtler drift — a different error-handling shape, a slightly different logging call signature — because it doesn't announce itself as clearly as a new dependency does.

Fix: pull up the nearest existing file that does something similar and read them side by side, not just the new file in isolation. Drift is easiest to see in contrast, not in isolation.

---

**Pitfall 4: Accepting working-but-foreign code because fitting it feels like extra, unbillable work**

The tell: you tell yourself "I'll clean this up later" and merge the foreign pattern as-is, because the refactor to make it belong feels like a tax on top of an already-finished task.

Fix: budget the fit-to-system pass as part of the task, not an optional extra. The refactor is cheapest the moment the code lands — before anything else depends on the pattern you're about to normalize.

---

**Pitfall 5: Doing the fit-to-system pass without writing the cost note**

The tell: you refactor the code to belong, quietly, and move on — so nobody on the team, including future-you, learns what almost happened or why the refactor mattered.

Fix: write the one or two sentences down. The note is what turns a single save into a repeatable lesson — for you, for reviewers, and for whoever reads the PR history later trying to understand why a convention exists.

---

**Pitfall 6: Fixing the instance and skipping the systemic change**

The tell: you refactor this one generated change to fit, feel satisfied, and never touch the context files or codebase structure that made the model miss it in the first place — so the identical local optimum reappears in the next PR, and the one after that.

Fix: always close with the "one change for next time" step. If nothing comes to mind, that's a signal to look harder, not a signal that nothing's needed — an undocumented convention or an undiscoverable abstraction is usually the real root cause.

---

## Terms Used

- **Local optimum**: A generated solution that is reasonable for the narrow problem the model could see, but disconnected from the wider system — correct in isolation, degrading in aggregate.

- **Fit-to-system review**: The review lens that asks whether a change belongs — sits at the right layer, reuses what exists, matches established conventions — as distinct from whether it is correct, efficient, or safe on its own terms.

- **Layer violation**: A change that reaches across an architectural boundary it isn't supposed to cross — e.g., a UI component holding business logic, or a controller calling the database directly instead of going through the layer built for that.

- **Convention drift**: The gradual divergence of a codebase from its established patterns — error handling, naming, date/time handling, dependency choice — caused by generated (or human) code that picks its own locally-reasonable approach instead of the existing one.

- **Reimplementation (quiet duplicate)**: A newly generated utility or abstraction that duplicates one already present in the codebase, created because the model couldn't see the existing one from its context window.

- **Active integration**: The discipline of refactoring generated code to fit the system before merging it, rather than merging working-but-foreign code and letting consistency erode over time.

- **System legibility**: The property of a codebase being easy to read, navigate, and reason about because it follows consistent, discoverable patterns — the quality that both correctness review and AI-assisted generation depend on, and that fit-to-system review protects.

---

## Going Deeper

**Read:** Pick a merged PR from the last few months that was AI-assisted and passed correctness review cleanly. Run a fit-to-system pass on it retroactively. Did it introduce a pattern that has since spread — for better or worse? That spread is the compounding effect this rung is built to catch earlier.

**Practice:** Next time you accept a generated change, before merging, spend five minutes doing nothing but the duplication search — grep for the concept the new code implements. Track how often you find something that already existed. Most engineers are surprised by the hit rate the first few times they actually look.

**Practice:** After your next fit-to-system pass, look specifically at the "one change for next time" you wrote. Did you actually make it, or did it stay a note in a PR comment? A rung you only apply reactively, PR by PR, caps out at slowing the drift. A rung you apply systemically — updating an AGENTS.md, deleting the duplicate helper outright, adding the lint rule — actually reverses it.

**Bridge to Rung 8:** Fitting code to the system after it's generated works, but it's reactive — you're always cleaning up after a model that couldn't see what you could see. Rung 8, "Prompt and Context as Engineering Inputs," moves the intervention earlier: instead of only hardening the output, you start engineering the input — the prompt, the surrounding context, the files and conventions you make visible to the model before it writes a single line. Done well, you encode the system's expectations directly into what the model sees, so more of what it produces already fits by the time it reaches you.
