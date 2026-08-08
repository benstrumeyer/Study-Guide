# L08 — Reading Git History for Intent and Context

> **The code tells you what; history tells you why**: version control is the permit archive beneath every puzzling floor.

**Tier:** Advanced  ·  **Lesson handle:** A recovered-intent writeup for a puzzling piece of code — blame a line to its commit/PR/ticket, use `git log -S`/`-G` to find where a behavior was introduced, and state in plain English what history explained that code alone could not.

---

## Intuition

Picture a building that has been renovated many times over sixty years. You are a contractor hired to knock through a wall for a new doorway. You do a visual check, the wall looks hollow, you start swinging the hammer — and then you hit something that rings like a bridge cable. You have just found a load-bearing element that someone installed in 1987 and that nobody documented. The drywall hides it completely. If you had pulled the renovation permits first, you would have seen a structural engineer's note explaining exactly why that cable is there and what it is carrying.

Git history is the permit archive. The current source code is the finished surface — the paint, the trim, the drywall. It shows you the present state of every room. But beneath each layer of paint is every prior layer, and beneath the walls are the structural decisions made by people who are sometimes long gone. A function that seems bizarre, a guard clause that reads like paranoia, an abstraction that appears grossly over-engineered for its current use: each of these is a load-bearing element someone installed for a reason. The code can no longer explain the reason — the renovation that made it puzzling erased the context. But the permits survive. The commit message, the pull request thread, the linked ticket: these are the contractor's notes, the structural engineer's report, the building inspector's sign-off.

When you are new to a codebase, you spend most of your time looking at the finished surface. Rung 8 teaches you to pull the permits — quickly, systematically, and with enough forensic judgment to know which walls are truly structural before you swing.

---

## What's actually happening

### git blame — every line attributed to its last-changing commit

`git blame <file>` annotates every line of a file with the commit hash and author that last modified it. The output looks like a side column of metadata running down the left side of the file: short hash, author name, date, line number, then the source line itself.

The most important word in that description is *last*. Blame shows you the commit that most recently touched each line — not the commit that wrote it in its original form. This is both its power and its main trap. If a line was reformatted, had its whitespace changed, or was shifted by an adjacent insertion, the blame commit may be a cosmetic commit with a message like "fix formatting" or "lint pass" — unhelpful. The line's real author is buried one layer deeper.

When `git blame` points you at a meaningful commit, the commit message is your first stop. A well-maintained codebase has messages structured something like: a short subject line (the "what"), then a blank line, then one or more paragraphs explaining the "why" — what problem prompted this, what alternatives were considered, what constraint ruled them out. You are reading for the why. If the subject line says "fix race condition in cache invalidation" and the body explains that the cache was being evicted in two threads simultaneously and the guard clause you are staring at was the synchronization fix, you now know: do not remove that guard clause. You would have removed it — it looks like dead code. The history saved you.

From the commit, your next hop is the pull request. Most modern Git hosting surfaces connect a commit to the PR that merged it. A PR thread often contains the richest documentation in the entire codebase: the author explaining the approach, reviewers pushing back, alternatives proposed and rejected, links to related bugs, edge cases raised in review. A puzzling line frequently becomes completely obvious after reading the two-paragraph review comment that prompted its addition. This is documentation that was never written anywhere else — it lives only in the PR.

From the PR, your final hop is the linked ticket or issue. Tickets carry the original problem statement, user-reported symptoms, or business requirement. They also sometimes carry constraints that never made it into code comments or PR descriptions — "we cannot change the API because customer X is pinned to this behavior" or "this must run in O(1) memory because we've seen OOM in production." Recovering that context transforms your understanding from "this code does X" to "this code does X because Y was a hard constraint and Z was the alternative we chose not to take."

This three-hop path — blame → commit → PR → ticket — is the core forensic move of rung 8. It takes three to five minutes per puzzling line when the history is rich. It costs you nothing except the habit of reaching for it.

```mermaid
flowchart TD
    A["git blame the puzzling line"] --> B{"Does the commit<br/>message explain why?"}
    B -->|Yes| Z["Recovered intent. Stop."]
    B -->|No, thin message| C["Follow to the PR"]
    C --> D{"Does the PR description<br/>or review thread explain it?"}
    D -->|Yes| Z
    D -->|No| E["Follow the linked ticket"]
    E --> Z
```
*Stop hopping as soon as one of the three layers explains the why — most puzzling lines resolve at the commit or the PR.*

### The pickaxe — finding where a behavior was born

`git blame` tells you who last touched a line. But sometimes you don't know which file to blame, or the behavior you are hunting was introduced and then moved, or you want to know when a particular string, flag, or pattern entered the codebase — not where it lives today but where it was first created.

This is what the pickaxe does. The two pickaxe flags are:

- `git log -S<string>` — finds every commit where the count of occurrences of `<string>` changed. In practice, this means every commit that added or removed that exact string. It is a literal search over diffs.
- `git log -G<regex>` — finds every commit where any line in the diff matches `<regex>`. Broader than `-S`: it catches commits where a matching line changed without the count changing (edits, not just additions/removals).

Use `-S` when you have an exact term: a function name, a feature flag string, a config key, an error message. Use `-G` when you need to match a pattern — the set of places that call a particular API shape, the set of commits that introduced any variant of a retry loop, anything with variable parts.

The pickaxe is the answer to the question "when was this behavior introduced?" You are not looking at the current state of the file. You are scanning the entire history of every diff, across every file, for the moment a particular piece of logic appeared. On large repositories with long histories this can take tens of seconds, but it will find what you are looking for.

Pair the pickaxe with `--all` to search across all branches, not just the current one. Pair it with `--` and a path to restrict the search to a subdirectory if you have a good guess where the change lives. Pair it with `-p` to show the diff of each matching commit inline — this lets you read the change in context rather than just its message.

```bash
git log -S'MAX_RETRY_ATTEMPTS' --oneline -- src/workers/retry.go
git show 4a1f9c2 --stat
```
*Find the commit that introduced the constant, then look at its message and the files it touched.*

A common pattern: you are reading a service and you find a constant `MAX_RETRY_ATTEMPTS = 7`. Seven is an odd number. Why not three, or ten, or an environment variable? You run `git log -S'MAX_RETRY_ATTEMPTS'` and you find the commit that introduced it — and the message says "increase retries to 7 per ops team request after incident-2024-03-15, see ticket #4892." You look up ticket 4892 and find a postmortem describing a cascading failure where three retries were insufficient during a network partition. The number seven is not arbitrary. It is a postmortem artifact. You now know never to lower it without re-reading that postmortem.

Without the pickaxe, you would have shrugged at 7 and perhaps changed it during a "cleanup" pass. That is a common failure mode — not malice, not carelessness, just the absence of a habit.

### File history — how a module evolved over time

`git log -- <path>` shows the commit history of a specific file or directory. Every commit that touched that file appears, in reverse-chronological order, with message and author. This is your documentary history of the module.

Reading it forwards (oldest first, which you get by appending `--reverse`) tells a story: what was the module originally, what problems caused it to grow, what big refactors reshaped it, what incremental features accumulated. You can see when the file doubled in size, when it was split into two, when a new collaborator started contributing to it.

Reading it backwards (the default, most recent first) gives you the current maintenance story: who has been actively working here, what kind of changes land (mostly bugs? mostly features? mostly performance?), how stable or churning the module is.

The flag `--follow` is essential for files that have been renamed. Without it, `git log` stops at the rename — as if the file appeared out of thin air when it was renamed from its old location. With `--follow`, git traces back through the rename and shows you the full history under the old name as well. For any file that has been in a codebase more than a few years, rename-following is likely to recover months or years of missing context.

Pair `git log -- <path>` with `-p` (show patch/diff inline) to read the actual changes rather than just the messages. For a module you need to understand deeply, reading the last twenty commits as patches takes twenty to forty minutes and gives you a remarkably clear picture of how the module thinks about its own evolution.

### Forensic/architectural reading — organic growth versus intentional design

Once you have a file's history, you can read it as an archaeologist. A file that accreted slowly over three years through fifty small commits — each adding a feature, fixing a bug, patching an edge case — has a different shape than a file that appeared in one large commit as part of a major refactor.

The difference matters for how you read the conventions in the file. An organically grown file often has layers of convention: the function at the top was written in year one and uses style A; the functions added in year two use style B introduced by a new team member; the functions at the bottom use style C introduced by a linter migration. If you read the file naively, you see inconsistency. If you read it forensically, you see strata — each layer made sense when it was written, and the inconsistency is an artifact of growth, not carelessness.

This also helps you identify who owns an area. "Ownership" in a codebase is not always a formal assignment. It is the accumulation of context — the person who has made thirty commits to a module over two years is the person who can answer your questions about it. Looking at `git log -- <path>` with `--format="%an"` (author name) and piping through a frequency count gives you a rough picture of who has been tending a module. In many teams this is more useful than any formal CODEOWNERS file, because the CODEOWNERS file is often aspirational where the commit history is empirical.

Organic growth also signals where the most fragile code lives. A module with high churn — many commits, many authors, frequent changes — is the riskiest place to make changes. Churn is not a judgment of quality; it often reflects genuine domain complexity or heavy product investment. But it is a signal that changes here carry higher blast radius and higher probability of conflict with in-flight work.

A big-bang refactor commit — one large commit that moved or renamed many things — is a different kind of forensic signal. It often represents a team agreeing to change conventions uniformly. After such a commit, the blame for large swaths of the file will point to the refactor, and the pickaxe is your tool for getting behind it to the original authorship.

### Following a commit outward to the PR thread and linked ticket

Not all context lives in the commit message. The commit message is what the author had time and discipline to write at merge time. Often the richer discussion happened earlier, during review.

PR threads are indexed conversations. A reviewer asked "why not use the existing cache here?" and the author replied "we tried that in PR #1203, but it has a TTL problem that surfaces under load — see ticket #3871." That exchange was never captured anywhere else. If you read only the code and the commit message, you will re-ask that question yourself, perhaps in a code review, perhaps in a production incident postmortem.

The habit of following a commit to its PR is a three-second action on most Git hosting platforms: the commit typically links back to the PR that merged it. From the PR you follow the issue link. The trail costs you one minute and can save you an hour of wrong-headed investigation.

One useful heuristic: if a commit message is sparse ("fix bug", "address review comments", "wip"), the PR thread is likely to be where the substance lives. Sparse commit messages often come from workflows where the PR description and comments carry the narrative and the commit message is treated as bookkeeping. You are not blocked by a thin commit message — you just need to follow the link.

### History as simultaneous orientation and debugging tool

There is a natural tendency to think of reading history as a separate activity from orientation and debugging. In practice they are the same activity from different angles.

When you are orienting in an unfamiliar codebase — trying to understand what a module does — reading its last fifteen commit messages in three minutes gives you the functional summary no README will. The messages say "add rate-limiting per tenant," "fix off-by-one in pagination," "extract billing from order service." You now know what this module is responsible for, what it has been recently changed to do, and what problems it has historically encountered.

When you are debugging — trying to understand why code behaves a certain way — history is the explanation for every inexplicable line. The inexplicable line is inexplicable only in the present. In its commit context, it was a carefully reasoned response to a specific problem. Blame first, always. The answer is usually there within two minutes.

The rule of thumb: before you delete, refactor, or simplify any piece of code that strikes you as unnecessary or wrong, blame it. Read the commit. Follow the PR if the commit message is thin. The cost is two minutes. The cost of skipping it can be a production incident.

### The spectrum: rich history to poor history

Git history exists on a quality spectrum, and your forensic strategy has to adapt.

On the rich end: teams with strong PR culture, commit message conventions (often enforced by templates), mandatory ticket links, and a policy against force-pushing or squash-all-commits-into-one. In these repos, blame is a first-class tool that almost always gives you what you need within three hops.

On the poor end: squashed merges where fifty small working commits become one commit with a message like "feature: user auth (#482)", no PR body beyond "done," and no ticket links. Here blame is still useful — it tells you when something was added and by whom — but the message gives you little. Your fallback is the PR link embedded in the squash commit message (most platforms inject this automatically even when messages are sparse), and the PR description if one was written.

At the worst end: repositories with no PR workflow, commit messages like "wip," "fix," "changes," and force-pushes that rewrote history. Here blame tells you when but not why. You are reduced to the code itself, your call-graph and data-flow work from rungs 5 and 6, and inference. This is genuinely harder — not impossible, but harder. Even poor history has some signal: the date context (what was happening in the product at that time?), the author (who can you ask?), and the shape of the diff visible with `-p` (what did the code look like before?).

A practical adaptation: when you hit a sparse commit, do not give up. Run the pickaxe with `-p` to see the full diff. Look at what code was removed when this line was added — the removed code often explains what problem the new code was solving. Read the surrounding context of the diff. The commit's parent diff is sometimes more informative than the commit message.

---

## The workflow (copy this)

1. **Identify the puzzling line or behavior.** You are reading a function, following a trace, or reviewing a data model and you hit something you cannot explain: a guard clause, a magic constant, an unexpected abstraction, a function that does something surprising.

2. **Run `git blame <file>` and find the commit that last changed that line.** If you are in a GUI or IDE, this is typically one click. If you are in a terminal, `git blame -L <start>,<end> <file>` restricts output to the relevant line range.

3. **Read the commit message.** Open the full commit with `git show <hash>`. Read the subject and body. Does it explain the why? If yes, you have your answer. If the message is thin, continue.

4. **Follow to the PR.** Most commit messages in modern repos include the PR number (e.g., "fix race condition in cache (#1492)"). Open the PR. Read the description. Skim the review thread for the comment that prompted the line you are investigating. Note any linked tickets.

5. **Follow to the ticket if needed.** Open the linked issue. Read the original problem statement, constraints, and any acceptance criteria. This is the most distal context — the original why before any implementation choices were made.

6. **Use the pickaxe if you do not know which file to blame.** When the behavior you are investigating could live anywhere — a flag, a behavior mode, a specific error string — run `git log -S'<exact string>'` or `git log -G'<pattern>'`. Add `-p` to see the diff inline. Add `--all` to search across branches.

7. **Read the file's history.** Run `git log --follow -- <path>` (with `--follow` if there is any chance the file was renamed). Scan the messages for the narrative arc. Note major inflection points: big refactors, ownership changes, periods of high churn.

8. **Record what you recovered.** Write the recovered-intent summary (the artifact for this lesson) while the context is fresh. This is not bureaucracy — it is the raw material for the module README or ADR you or a teammate will write later.

---

## Produce the artifact

The artifact is a **recovered-intent writeup** — a short document (one to two pages) that captures what history told you that the code alone could not. Its audience is the next person who arrives at this puzzling piece of code.

```markdown
## Recovered-Intent Writeup: <module or line under investigation>

**Date recovered:** <today>
**Investigator:** <your name>
**Code location:** <file:line or function name>

### What puzzled me
<Describe the line, constant, abstraction, or behavior that prompted the investigation.
Be concrete: "The guard clause at line 47 of cache.go that returns early if TTL < 8 seconds.">

### What the code alone said
<What could you infer just from reading the code? What was the gap — what did
code alone not explain?>

### What blame found
- Commit: <hash> — <short message>
- Author: <name>, <date>
- Commit body summary: <one or two sentences of what the message said>

### What the PR added
- PR: #<number> — <title>
- Key context from PR description or review thread:
  <quote or paraphrase the most important sentence or two>

### What the ticket added (if followed)
- Ticket: #<number> — <title>
- Original constraint or requirement recovered:
  <what the code had to do and why it couldn't be simpler>

### What pickaxe found (if used)
- Command run: `git log -S'<string>'` or `git log -G'<pattern>'`
- First commit introducing this behavior: <hash>, <date>, <author>
- What this told me about when/why the behavior was born:
  <one paragraph>

### File history signal (if read)
- High-churn period: <dates> — <what was changing then>
- Major refactor: <commit hash> — <what it did>
- Apparent owner(s): <author names from frequency analysis>

### What history explained that code could not
<This is the payoff paragraph. Write two to four sentences stating the recovered intent
in plain English: what this code is doing, why it exists in this form, what constraint
shaped it, and what would break if you removed or changed it naively.>

### Safe-change guidance (optional)
<If you now understand the code well enough to state what changes are safe and
what changes would require revisiting the original constraint, write it here.>
```

Fill this out while the browser tabs are still open. Even a partial writeup — just the "what puzzled me" and "what history explained" sections — is worth more than a mental note you will not retain.

---

## Pitfalls

**Pitfall 1: Cleaning up a line whose purpose lives only in history**

The tell: you are doing a cleanup pass, you find a line that looks redundant or overly cautious, you remove it, tests pass, you ship — and something breaks in production under a specific condition. The test suite did not cover the scenario the line was protecting against because the scenario was a production edge case documented only in a ticket from three years ago.

Fix: blame before you delete. This takes two minutes. Treat every piece of code that looks like unnecessary caution as a potential postmortem artifact. The cleanup instinct is good, but it must always be preceded by a blame check. If blame reveals a cosmetic commit, check the blame of the prior revision — one hop further back.

---

**Pitfall 2: Trusting blame after a reformat or rename that buried the real author**

The tell: blame points to a commit with message "apply prettier" or "rename module to new convention." The commit is recent, the author is a bot or a developer doing housekeeping, and the message tells you nothing about why the line exists.

Fix: step back one revision. `git blame <hash>^ -- <file>` runs blame against the parent of the cosmetic commit. This shows you the blame as it was before the reformat, pointing to the original meaningful commit. On most Git hosting platforms you can also navigate to the file at the prior commit and run blame there. Blame is not a single-shot command — it is a tool you apply iteratively until you reach a meaningful commit.

---

**Pitfall 3: Dismissing squashed history as useless**

The tell: a repo uses squash-and-merge for all PRs, so every merge commit has one large diff and a message like "feat: add payment processing (#2041)." You look at the message and assume there is nothing to learn because the individual working commits are gone.

Fix: the PR link is almost always preserved even in squash workflows. Open PR #2041. The description, the review thread, and the linked tickets are all still there. Squashing destroys the fine-grained commit-level narrative but does not destroy the PR-level narrative. Additionally, use `-p` with the pickaxe to see the full diff of the squash commit — reading the diff often recovers context that the message elides.

---

**Pitfall 4: Reading the diff but never the message or ticket**

The tell: you run `git show <hash>` and skip straight to the diff, skimming for the changed lines. You find the line, confirm it was added in this commit, and stop. You do not read the commit body, do not open the PR, do not follow the ticket.

Fix: the diff tells you what changed; the message tells you why. Make it a discipline to read the message body before the diff — treat the message as the abstract and the diff as the supporting material. The message is frequently more useful than the diff for recovering intent.

---

**Pitfall 5: Assuming the most recent author is the owner**

The tell: you run `git log -- <path>` and see that the last five commits were by one person, so you go to that person with every question about the module. But those five commits were all dependency upgrades and linting fixes — mechanical changes with no domain understanding. The person with real context made their last commit eighteen months ago and may have left the team.

Fix: look at commit *content*, not just recency. A frequency analysis of authors is a useful first approximation, but follow up by reading the messages — who made changes that demonstrate domain understanding? Who wrote the big architectural commit? Recency is a signal about who is currently active; content is a signal about who actually knows the module.

---

**Pitfall 6: Skipping history under time pressure and paying for it later**

The tell: you are in a rush to ship a fix. The puzzling line is in your way. You comment it out, tests pass, you move on. Two weeks later the puzzling line's absence surfaces as a bug in a scenario the test suite does not cover.

Fix: even under time pressure, blame is a two-minute investment with potentially enormous returns. Build the habit before you need it under pressure. When you have done it a hundred times it becomes automatic — you will reach for blame the way you reach for go-to-definition, reflexively, without it feeling like extra work.

---

## Terms used

- **git blame** — a command that annotates each line of a file with the commit hash and author that last modified it, providing the starting point for tracing why a line exists.

- **commit** — a recorded snapshot of changes in version control, carrying a message intended to explain the reason for the change; the atomic unit of history.

- **pull request (PR)** — a proposed set of changes submitted for review before merging, typically carrying a description, review thread, and links to related issues; the richest single source of intent documentation in a well-maintained repo.

- **issue / ticket** — a tracked task, bug, or requirement in a project management system, frequently linked from PRs; carries the original problem statement and constraints that drove the work.

- **pickaxe** — the `git log -S<string>` / `-G<regex>` family of flags that search commit history for changes that added or removed matching code, used to locate where a behavior was introduced when you do not know which file to blame.

- **git log -- path** — the command for viewing the commit history of a specific file or directory, restricted to commits that touched that path.

- **--follow** — a flag for `git log` that traces a file's history through renames, preventing history from appearing to start at the rename event.

- **squash** — collapsing multiple commits into a single commit at merge time, which reduces history granularity but typically preserves the PR link in the squash commit message.

- **churn** — the frequency with which a file or area of the codebase changes; high churn signals complexity, heavy investment, or instability, and is a risk indicator for new changes.

- **ADR (architecture decision record)** — a short document capturing a design decision, its context, the alternatives considered, and the rationale; the durable form of the context you recover from history.

- **blameless** — in postmortem culture, conducting analysis without assigning personal fault, focused on systemic causes; unrelated to `git blame` the command, but sharing the spirit of understanding what happened and why.

- **blast radius** — the scope of code and behavior a change can affect; high-churn areas typically have large blast radii.

---

## Going deeper

**Read:** The git documentation for `git blame`, `git log`, and `git show` is terse but complete. The `--help` flag for each is worth reading once, specifically for flags like `-L` (restrict blame to a line range), `-w` (ignore whitespace in blame), `-C` and `-M` (detect moved or copied lines), and `--diff-filter` (restrict log to commits that added/deleted rather than modified). These flags make the basic commands significantly more powerful.

**Practice:** Find a module in any codebase you have access to — open source works well — that has at least three years of history. Pick three lines that puzzle you on first reading. Run the full blame-to-commit-to-PR workflow on each. Write the recovered-intent paragraphs. Notice how often the code that seemed strange became completely sensible after two minutes of history reading.

**Practice:** Run `git log -S` on an open-source project for a feature flag name or a prominent error message. Read the commit that introduced it and the one or two commits that modified it. Notice what the diffs look like versus what the messages say — practice letting the message lead.

**Bridge to Rung 9:** You now have five instruments: search (rung 3), entry-point tracing (rung 4), call-graph and layering (rung 5), data-flow (rung 6), tests as probes (rung 7), and history (rung 8). The expert on rung 9 does not use these instruments sequentially — they compose them rapidly, in parallel, each signal corroborating or disconfirming the others, to triangulate the exact insertion point for a change in a large unfamiliar codebase within hours rather than days. The art is knowing which instrument to reach for first given the shape of the question, and when you have enough corroborating evidence to act. Rung 9 is about that composition under time pressure — the full method in motion.
