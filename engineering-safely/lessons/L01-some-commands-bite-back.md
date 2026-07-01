# Some Commands Bite Back

> **The half-second between typing a command and pressing Enter is where this whole discipline lives.** Operations divide cleanly into reads — which only look at the world and can never harm it — and writes, which change it, with consequences that range from trivial to career-defining.

**Tier:** Beginner  ·  **Lesson handle:** A tagged list of ten operations from your own daily work — each marked read/write, each write marked by target environment (throwaway/shared/production), with the three scariest circled and a one-sentence reason each.

---

## Intuition

Picture a professional kitchen. On the counter in front of you: a cutting board, a recipe card, and a chef's knife.

Reading the recipe card cannot hurt you. You can read it wrong, misunderstand a step, lose your place entirely — none of it matters yet, because you have not touched anything. You can read it ten times, hand it to someone else, read it again. The ingredients sit undisturbed. The world is exactly as you found it.

The knife is different. Not because a knife is inherently dangerous — a knife sitting in a drawer is inert — but because the moment you pick it up and move it across the onion, something in the world has changed. The onion is cut. That cut cannot be uncut. A skilled chef moves quickly and confidently because they have precise intent and a trained hand; a nervous amateur moves slowly and still cuts themselves because slowness alone is not the same as care. The difference is not speed. It is attention — knowing that you are now holding something that changes things.

The discipline in this guide is exactly this distinction, scaled up across every command you type. A `git status` is reading the recipe card. A `git reset --hard` is bringing the knife down. A `SELECT *` is leaning over the pot and smelling what's in it. A `DELETE FROM users` is pouring the pot down the drain. The question you are training yourself to ask in the half-second before Enter is: *am I about to read something, or am I about to change it?* That question, asked as a reflex, is the seed of everything that follows.

---

## What's Actually Happening

### The read/write divide

Every operation you perform against a system — a database, a filesystem, a Kubernetes cluster, a Git repository, a cloud provider — does one of two things. It either observes state, or it modifies it. These are not a spectrum; they are a hard categorical line.

**Read operations** retrieve information without touching it. They are, in formal terms, *idempotent*: you can run them once or a thousand times and the world looks the same afterward. If you are wrong about what you think you are doing — if your `SELECT` has a bad `WHERE` clause, if your `kubectl get` is pointed at the wrong namespace, if your `git log` is in the wrong branch — that wrongness has zero cost. You look at unexpected output, you realize your mental model was off, you correct your understanding, you run it again. There is no cleanup. There is no damage. There is only information.

**Write operations** change something: they create, modify, or delete state. That state change may be trivially cheap to undo — toggling a feature flag back to `false` takes ten seconds. Or it may be practically impossible — deleting a table with no backup and no transaction wrapper, force-pushing to a protected branch and losing commits that others had already pulled, removing a production secret that your service depends on. Between those poles is everything else, and the entire discipline of this guide is about spending your finite caution appropriately across that range.

Here are concrete pairs that make the divide visible:

| Read | Write |
|------|-------|
| `git status`, `git log`, `git diff` | `git reset --hard`, `git push --force`, `git checkout -- .` |
| `SELECT id, email FROM users WHERE id = 42` | `DELETE FROM users WHERE id = 42` |
| `ls`, `cat`, `less`, `find` | `rm`, `mv`, `chmod -R` |
| `kubectl get pods -n production` | `kubectl delete pod -n production` |
| `terraform plan` | `terraform apply`, `terraform destroy` |
| `aws s3 ls s3://my-bucket/` | `aws s3 rm s3://my-bucket/ --recursive` |
| `psql` + `\dt` (list tables) | `DROP TABLE payments;` |

Notice that in each pair, the read command is perfectly safe to run with incomplete understanding. If you are not sure what namespace your pods are in, run `kubectl get pods --all-namespaces` and look. You cannot break anything by looking. The write command, by contrast, requires that your mental model be correct *before* you press Enter, because after is too late.

This asymmetry is so consistent that it gives you a useful starting heuristic: **when in doubt, reach for the read first.** Before you delete, select. Before you apply, plan. Before you reset, log. The read is free; the write is not.

### The flinch

Most experienced engineers have a scar. A dropped database. A mass-deleted file tree with no backup. A force-push that overwrote a colleague's week of work. A billing API called in a loop against production instead of the sandbox. The scar is what installed the flinch — that brief, involuntary pause before pressing Enter on a state-changing command, the instinctive re-reading of what you just typed, the small voice that says *wait, is this right?*

The problem with learning from scars is that scars are expensive. The goal of this rung is to install the flinch deliberately, without the scar.

The flinch is not hesitation born of fear. It is not typing more slowly or second-guessing every keystroke. It is a single, disciplined beat of attention, triggered specifically when you notice that you are about to *change something*. The trigger is the presence of a write. Reads do not need the flinch — they are free. Writes earn it, in proportion to the cost of being wrong.

What does the flinch look like in practice? It looks like: you finish typing a command, your finger hovers over Enter, and you ask yourself three questions in under two seconds:

1. Is this a write? (If no, run it without a second thought.)
2. Where is it pointed? (Local throwaway? Shared dev? Production?)
3. If this is wrong, how bad is the worst case?

If the answers are "yes, production, and very bad" — you slow down. You re-read the command. You confirm the target environment. You check whether there's a dry run or a preview mode available. You might ask a colleague to read it over your shoulder. If the answers are "yes, local Docker container, and I can recreate it in thirty seconds" — you press Enter and move on. The flinch serves calibration, not paralysis.

### Environment as a multiplier

The same command has wildly different weight depending on where it runs. This is one of the most important ideas in this rung, and one of the most commonly underestimated.

Consider `rm -rf ./data/`. On your laptop against a local development directory that you created an hour ago: barely worth thinking about. Against a staging server that four other engineers are actively using to test the next release: a bad afternoon. Against a production volume that stores six months of customer uploads: a disaster with regulatory and contractual consequences.

The command is identical. The characters on screen are identical. The damage potential differs by orders of magnitude, because of where the shell is pointed.

"Production" is not a technical label; it is a category of consequence. Production is wherever real people's real data, money, or work lives. It is the system your business actually depends on to function. A startup with two hundred users and no SLA has a production environment. A personal project with paying customers has a production environment. Staging and dev environments matter and deserve care, but they are recoverable — production is where recovery failures make headlines or end companies.

The practical implication is that your shell prompt, your database connection string, and your cloud CLI configuration are load-bearing information. Before you run a write command, knowing *where* you are pointed is not optional. This sounds obvious. The classic horror story is an engineer who had a terminal open to each environment, forgot which one had focus, ran a destructive command, and discovered the mistake about three seconds after pressing Enter. The remedy is not to be smarter. It is to make the environment visible and check it habitually as part of the flinch.

Some teams customize their terminal prompt to show the current Kubernetes context, the active database connection, or the AWS profile. Some CI systems inject the environment name into the session in a way that is hard to miss. Some scripts refuse to run against production without an explicit flag. All of these are downstream applications of this one idea: environment is a multiplier, and a multiplier you cannot see will eventually surprise you.

### Writes are a spectrum, not a binary

Even within the world of writes, the risk is not uniform. You need to develop a sense of the spectrum.

At one end: low-stakes, fully reversible writes. Toggling a feature flag off. Adding a log line and redeploying. Updating a user preference in a dev database with no real data. Creating a new file in a local branch. These are writes that you perform dozens of times a day, and they deserve about as much ceremony as reads — very little.

Moving up the spectrum: writes that are reversible with some work. Deploying a bad build to production (reversible — roll back the deploy). Merging a bad PR to main (reversible — revert commit). Inserting a malformed row into a database (reversible — delete or update the row). These deserve care and good process, but they are not catastrophic if you catch them in a reasonable timeframe.

Further up: writes that are hard to reverse and have significant blast radius. Dropping a database column that turns out to still be in use. Running a data migration without a transaction. Deleting files that you did not realize were depended on. Force-pushing a branch that others had already pulled. These require real ceremony — reviewing, dry-running, getting a second opinion.

At the far end: writes that are effectively irreversible without substantial investment, and that cause immediate, widespread harm. Dropping a production table with no backup. Deleting a cloud storage bucket containing data that was not replicated. Running a billing operation in production that charges real customers incorrectly. These are the one-way doors that this guide will spend several rungs discussing, and they deserve the most serious attention the discipline provides.

The point of understanding this spectrum is not to memorize a classification scheme. It is to develop the instinct to ask, for any write operation: *how reversible is this, and how wide does the damage spread if I am wrong?* Those two questions will appear again in rung 2 as a formal coordinate system. For now, just notice that you already have intuitions about them, and that cultivating those intuitions is the work of this guide.

### Calibration, not fear

There is a failure mode on each end of the attention dial.

The reckless end: treating every command as equally safe, running writes against production with the same casual confidence you bring to `git status`, because you are in a hurry, because you have done it before without incident, because the command looks simple. This is how experienced engineers have disasters — not from ignorance, but from the overgrown comfort that comes from having done it a hundred times without a problem. The hundred-and-first time is not safer because of the first hundred.

The paralytic end: treating every command as equally dangerous, slowing to a crawl on everything, second-guessing reads, asking for approval on trivial local changes. This is also a failure, and not a safe one. Engineers who are afraid of their tools become slow, and slowness has real costs: slower incident response, slower shipping, frustrated teammates, learned helplessness. Fear does not make you safer. Knowledge and calibrated attention make you safer.

The goal is calibration: spending caution in proportion to the possible harm. The flinch exists for writes against shared or production environments with non-trivial blast radius. It does not exist for `git status`. The same engineer can run both — the fast, habitual one and the slow, deliberate one — by having a clear sense of which is which.

This is the deeper lesson of the kitchen knife analogy. A good chef does not hold every tool in trembling reverence. They use most tools freely and confidently. But when they pick up the sharpest knife for the most precise cut, something in their posture changes. The grip is intentional. The hand is steady. The focus narrows. Not because they are afraid, but because they have calibrated attention to the situation. That is exactly the skill this rung begins to build.

### Why this rung comes first

Every subsequent lesson in this guide is a refinement of the same basic question: *how do I spend my finite caution well?* Blast radius and reversibility give you coordinates (rung 2). One-way doors give you a formal decision test (rung 3). Dry-runs let you preview before committing (rung 4). Backups and rollback thinking let you pre-position a way out (rung 5). Staged rollouts shrink blast radius by design (rung 6). Safe migrations, guarded scripts, pre-mortems, culture — all of these are downstream answers to the question this rung poses.

But you cannot spend caution well if you do not first recognize that there is something to spend it on. The engineer who has not distinguished reads from writes, or who treats all environments as interchangeable, does not need a more sophisticated process. They need this rung first: the foundational recognition that some commands bite back, and that the ones that do are distinguishable from the ones that don't, before you press Enter.

---

## The Workflow (copy this)

Use this sequence every time you are about to run a command that might change state.

**Step 1: Classify.**
Look at the command you just typed. Ask: does this read state, or change it? If it reads (SELECT, git status, kubectl get, ls, terraform plan, curl GET), proceed without ceremony. If it writes (DELETE, INSERT, UPDATE, rm, kubectl delete, terraform apply, git push), proceed to step 2.

**Step 2: Identify the target environment.**
Where is this command pointed? If you are not certain, find out before continuing. Check your shell prompt, your database connection string, your cloud CLI profile, your kubectl context. If it is a throwaway local environment, note that and proceed. If it is a shared or production environment, proceed to step 3.

**Step 3: Assess the worst case.**
If this command runs with an error in your mental model — wrong table, wrong namespace, wrong bucket, wrong scope — what is the worst realistic outcome? Can you undo it in thirty seconds? In a day of work? Not at all? The answer sets your ceremony level.

**Step 4: Apply proportionate ceremony.**
- Low risk (local throwaway, trivially reversible): run it.
- Medium risk (shared environment, reversible with work): re-read the command carefully, confirm the scope, consider whether a preview is available.
- High risk (production, hard or impossible to reverse): read it twice, check the scope explicitly, use a dry-run or preview if available, consider asking a colleague to read it.

**Step 5: Run and observe.**
After a write, confirm the expected outcome. Do not run a write and immediately move on to the next thing without checking that it did what you intended. This is where mistakes that could be caught quickly become mistakes that compound.

---

## Produce the Artifact

Build your tagged ten-operation table. Pull ten real operations from your actual daily work — not hypothetical ones, real commands or actions you run or have run recently. Fill in the table honestly.

```
## My Ten Operations — Read/Write Inventory

| # | Operation | Read/Write | Environment | Notes |
|---|-----------|------------|-------------|-------|
| 1 | git status | Read | local | |
| 2 | git reset --hard HEAD~1 | Write | local | |
| 3 | SELECT * FROM orders | Read | prod replica | |
| 4 | UPDATE users SET role='admin' WHERE id=? | Write | production | ⭕ |
| 5 | kubectl get pods -n staging | Read | staging | |
| 6 | kubectl delete pod -n production | Write | production | ⭕ |
| 7 | terraform plan | Read | n/a (plan only) | |
| 8 | terraform apply | Write | production | ⭕ |
| 9 | rm -rf ./node_modules | Write | local | |
| 10 | aws s3 ls s3://my-bucket/ | Read | production | |

## Three Scariest (circled above):

4. UPDATE users SET role='admin' — scoped only by a single id, but if the id is wrong 
   or if WHERE clause is accidentally dropped, it modifies real user accounts with no 
   automatic rollback.

6. kubectl delete pod -n production — easy to run against wrong namespace; pod 
   deletion in production may disrupt live traffic if not handled gracefully by the 
   deployment controller.

8. terraform apply — may modify or replace infrastructure resources; some replacements 
   destroy existing resources before creating new ones, with no undo.
```

Guidelines for filling this in honestly:
- Use operations you actually run, not ones that sound impressive or scary.
- If you do not touch production directly, say so — your scariest writes might be against a shared dev database.
- "Throwaway" means you could recreate the environment from scratch in under an hour with no other person affected.
- "Shared" means other people depend on this environment even if it is not serving real customers.
- "Production" means real people's data, money, or work.
- The point of circling the three scariest is to force a ranking, not to create a comprehensive risk matrix. Trust your gut; refine later.

---

## Pitfalls

**Pitfall 1: Treating all commands as equally scary.**
*The tell:* You add ceremony to every single operation regardless of impact — you pause and double-check `git status`, you ask a colleague before running `SELECT 1`, you feel anxious about any command that involves production *data you are only reading*. You are slow everywhere, which means you have no extra capacity to be slow where it matters.
*Fix:* Internalize the read/write line. Reads are free. Spend your caution budget on writes, and within writes, on the ones with real blast radius. Reserve ceremony for the situations that earn it.

**Pitfall 2: Treating all commands as equally safe.**
*The tell:* You run write operations against production with the same muscle memory you bring to `git log`. You have a mental model of "I've done this a hundred times" that has never been stress-tested. Your production terminal tab looks just like your local one.
*Fix:* Install the flinch deliberately. Every write command that targets a shared or production environment gets a conscious beat of attention. Not paranoia — one deliberate second of re-reading before Enter.

**Pitfall 3: Assuming local habits transfer safely to production.**
*The tell:* You have a habit of running `rm -rf ./data && mkdir data` locally to reset a dev environment. One day you are moving quickly in a production terminal, or a script you wrote for local use gets run in the wrong context, and the habit fires.
*Fix:* Local habits are local habits. They do not travel. Scripts that encapsulate local habits should explicitly validate their target environment before running. This is formalized in rung 8 (guarded scripts), but the seed is here: the command that is safe locally is not safe anywhere you paste it.

**Pitfall 4: Confusing typing slowly with being careful.**
*The tell:* You type `DELETE FROM orders WHERE status='pending'` very slowly, one character at a time, squinting at the screen. You press Enter. The command was wrong and you did not catch it. Deliberate typing felt like safety.
*Fix:* Being careful means verifying your mental model before committing, not performing the physical motions of carefulness. Read the whole command once it is complete. Use a dry-run or preview. Run the scoped SELECT first. Slowness of typing is theater; correctness of the model is the actual goal.

**Pitfall 5: Forgetting which environment your shell is pointed at.**
*The tell:* You have three terminal tabs open — local, staging, production. You think you are in the staging tab. You run a write command. You are not in the staging tab.
*Fix:* Make the environment visible before running any significant write. Check your prompt, your database URL, your kubectl context, your cloud CLI profile. The one-second check is worth it. Some teams enforce this with prompt customization or environment-specific color schemes. Do not rely on memory alone; memory is lossy under pressure.

**Pitfall 6: Completing the write and immediately moving on.**
*The tell:* You run the DELETE, the deploy, the migration. You immediately switch to the next task. Ten minutes later, someone pings you: something is wrong. The write did not do what you expected, and ten minutes of compounding has made it worse.
*Fix:* After a write, confirm the expected outcome before moving on. Run the corresponding read. Check the row count. Look at the deployment health. Verify the migration result. The write is not finished until you have observed that it did what you intended.

---

## Terms Used

- **Read operation:** Any command or query that observes state without changing it. Reads are idempotent — running them zero, one, or many times leaves the world identical. Examples: SELECT, git log, kubectl get, ls, terraform plan.

- **Write operation:** Any command or query that creates, modifies, or deletes state. A write command changes the world, and the change may range from trivially reversible to effectively permanent. Examples: DELETE, git reset --hard, kubectl delete, rm, terraform apply.

- **Idempotency:** The property of an operation where running it multiple times produces the same result as running it once. Reads are always idempotent. Some writes can be designed to be idempotent (running the same INSERT twice produces the same final state), but many are not by default.

- **Production:** The environment where real people's real data, money, or work lives — the system your organization or product actually depends on. Not a technical label but a category of consequence. Anything serving real users or storing real customer data is production.

- **Blast radius:** How wide the damage spreads if an operation goes wrong. A command that affects one row has a small blast radius; a command that affects every row in a table, or every resource in an account, has a large one.

- **Reversibility:** How easily the effect of a write operation can be undone. Toggling a flag is highly reversible. Dropping a table with no backup is not reversible at all. Most operations fall somewhere between these extremes.

- **Calibration (of caution):** Spending attention and ceremony in proportion to the possible harm of an operation, rather than uniformly across all operations. Calibrated caution is fast where safety is cheap and deliberate where mistakes are expensive.

- **The flinch:** The deliberate one-beat pause a practitioner installs between finishing a write command and pressing Enter — a trigger for the questions "where is this pointed?" and "what is the worst case?" The flinch is trained into reflex rather than waiting to be installed by a scar.

- **Acknowledge (state-changing command):** The explicit act of re-reading and confirming a write command before executing it. The acknowledgment is the flinch in practice.

- **Environment (as multiplier):** The context in which a command runs — local throwaway, shared development, staging, production — which multiplies the weight of any write operation performed in it. The same command has very different risk profiles in different environments.

- **Safety theater:** The performance of caution without the substance of it. Typing slowly, adding extra spaces, re-reading a command while not actually processing it — these look like care but provide no protection. Real safety comes from a correct mental model verified before execution.

- **Wide-and-irreversible corner:** The most dangerous region on the risk landscape: operations that affect many things and cannot be undone. These are the operations that deserve the most ceremony. Formal treatment of this coordinate system begins in rung 2.

---

## Going Deeper

**Read:**
There is no substitute for your own incident retrospectives. If your team does not write them after close calls or actual incidents, start. The pattern of "engineer was in the wrong environment and did not realize it" or "write was run without previewing scope" appears with remarkable regularity. Reading them is the vicarious scar.

For the specific failure mode of unscoped database writes, any introductory treatment of SQL safety will cover parameterized queries and transaction discipline. The habits there — `BEGIN` before destructive changes in a console session, `ROLLBACK` available on your fingers — are small applications of the ideas in this rung.

**Practice:**
Take your ten-operation table and run each command in the environment it targets — but before each write, practice the full three-question flinch out loud: "Is this a write? Where is it pointed? What is the worst case?" The goal is not to slow down every future execution; the goal is to wire the questions into the moment of transition from read to write so that the flinch becomes automatic.

Pick one write operation from your daily workflow that you currently run on autopilot. Next time you run it, pause deliberately, read the full command, confirm the environment, and only then execute. Do this for one week with that one command. The habit installs faster when it is attached to a specific trigger you encounter repeatedly.

**Bridge to rung 2:**
The vocabulary you have built in this rung — reads versus writes, environment as a multiplier, the spectrum from trivial to catastrophic — is intuitive but imprecise. "Changes state" and "against production" are useful first approximations, but they leave a lot of questions open. What if a write is against production but only affects a single row? What if it affects ten million rows but is trivially undoable? What if the blast radius is narrow but the operation is completely irreversible?

Rung 2 answers these questions by giving you a proper coordinate system: two axes — blast radius and reversibility — that let you plot any operation precisely and allocate ceremony to the operations that live in the dangerous quadrant. "Wide-and-irreversible" becomes a formal concept, not just an intuition, and you get a vocabulary for the full space between "totally safe" and "career-ending." The flinch you installed here will become a navigation instrument once you have the map.
