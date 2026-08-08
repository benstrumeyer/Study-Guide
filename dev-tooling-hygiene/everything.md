Dev Tooling Hygiene. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/dev-tooling-hygiene/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/dev-tooling-hygiene/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/dev-tooling-hygiene/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/dev-tooling-hygiene/high-level-lesson.md)
5. [Hygiene Is An Economic Argument](https://github.com/benstrumeyer/Study-Guide/blob/main/dev-tooling-hygiene/lessons/L01-hygiene-is-an-economic-argument.md)
6. [The Yolo Catalogue](https://github.com/benstrumeyer/Study-Guide/blob/main/dev-tooling-hygiene/lessons/L02-the-yolo-catalogue.md)
7. [Your Machine Is An Environment](https://github.com/benstrumeyer/Study-Guide/blob/main/dev-tooling-hygiene/lessons/L03-your-machine-is-an-environment.md)
8. [Credential Hygiene At The Keyboard](https://github.com/benstrumeyer/Study-Guide/blob/main/dev-tooling-hygiene/lessons/L04-credential-hygiene-at-the-keyboard.md)
9. [Agentic Workflow Hygiene](https://github.com/benstrumeyer/Study-Guide/blob/main/dev-tooling-hygiene/lessons/L05-agentic-workflow-hygiene.md)
10. [Reversibility At The Keyboard](https://github.com/benstrumeyer/Study-Guide/blob/main/dev-tooling-hygiene/lessons/L06-reversibility-at-the-keyboard.md)
11. [The Verification Habit](https://github.com/benstrumeyer/Study-Guide/blob/main/dev-tooling-hygiene/lessons/L07-the-verification-habit.md)
12. [Reproducibility And The Shared Baseline](https://github.com/benstrumeyer/Study-Guide/blob/main/dev-tooling-hygiene/lessons/L08-reproducibility-and-the-shared-baseline.md)
13. [Working Inside Someone Elses Rules](https://github.com/benstrumeyer/Study-Guide/blob/main/dev-tooling-hygiene/lessons/L09-working-inside-someone-elses-rules.md)
14. [Setting The Standard](https://github.com/benstrumeyer/Study-Guide/blob/main/dev-tooling-hygiene/lessons/L10-setting-the-standard.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/dev-tooling-hygiene/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/dev-tooling-hygiene/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/dev-tooling-hygiene/dictionary.md)


Part 1. Index.

Dev Tooling Hygiene.

This guide is for anyone who writes code with real tooling in their hands, an agent that can run commands, a shell with sudo, a laptop with credentials on it, and wants the habits that build up around that tooling to still be worth something the day someone else's rules show up. That's the economic argument the whole guide runs on: a habit is either an asset or a liability, and you can't tell which just by watching it work today. A bypass flag and a scoped approval can feel identical at 2am, same keystrokes, same speed, same green checkmark, but only one of them survives contact with a policy, an audit, or a teammate who didn't write it. The other one is quietly borrowing against a bill that comes due at the cutover: the day you join an org, inherit a review, or hit a compliance gate, and discover the muscle memory you built has to be rebuilt from scratch, in public, while you're trying to look competent.

To be explicit: this guide does not moralise. Working fast and alone, with bypass flags on, in your fingers, and root on your own box, is a legitimate way to work, it is not a character flaw and nobody here is going to tell you to slow down for its own sake. The only claim is narrower and load bearing: some shortcuts are reversible and some aren't, and the irreversible ones are the only category worth building a different habit around, because they're the ones that don't un happen when you're wrong. Everything else in this guide is just working out, case by case, which shortcuts are which, and what the same speed substitute looks like.

Three things this guide deliberately leaves to their own guides rather than absorbing: the specifics of behaving inside someone else's production environment once you're in it (deploy windows, break glass procedure, who can touch what) live in./production access discipline/ index.md; where secrets are supposed to live and how they're supposed to move lives in./secrets management/ index.md; and the catalogue of things that go wrong specifically because of engineering work, outages, breaches, the stuff with a name and a postmortem, lives in./occupational hazards/ index.md. This guide is upstream of all three: it's about the keyboard level habits that determine whether you show up to those situations ready or exposed.

Start here.

If you read nothing else, read Lesson 01 for the cost model and Lesson 06 for the single habit that pays for itself fastest.

The ladder.

Companion guides./production access discipline/ index.md, the rules once you're actually inside someone else's production environment./data custody/ index.md, who's allowed to hold what data, and for how long./secrets management/ index.md, where credentials are supposed to live and how they rotate./hardening ai generated code/ index.md, vetting the output of agentic coding, not just the process that ran it./git workflow/ index.md, the team level conventions this guide's local git habits feed into./environments/ index.md, the dev/staging/prod boundary this guide assumes exists./occupational hazards/ index.md, the incidents these habits are trying to keep you out of./processes/ index.md, the organizational side of the controls this guide covers from the keyboard./habit formation/ index.md, the general mechanics of how any habit, good or bad, gets built./code review/ index.md, where a reviewer catches what your own hygiene habits didn't.


Part 2. Rubric.

Rubric, Dev Tooling Hygiene.

Ten levels, matched to the ten rungs. Each level names what you can do unaided,
what you can't do yet, and the behavioural observable, the thing someone watching your terminal
for a week would actually notice. Levels are about habits, not knowledge; you can read every rung of
this guide and still be at level 2, because the artifact of this guide is what your fingers do by
default.

Upper levels are deliberately not "enforces more rules." They're about setting norms other people
can live inside without becoming the person everyone routes around.

Level 1, Aware of the cost model.

Can do unaided: State why hygiene is an economic rather than a moral argument, that certain
habits are cheap now and expensive at the cutover. Name the fastest things in your own workflow that
a real org would not permit.

Cannot yet: Distinguish reliably between fast and reversible (fine, do more of it) and
fast and irreversible (the only category that needs ceremony). Still sorts actions by how careful
they feel.

Observable: Can answer "what would break if you had to stop using that flag tomorrow?" without
getting defensive about it.

Level 2, Recognizes the YOLO family.

Can do unaided: Spot the shared shape across skip permission modes,
disabled TLS verification, reflexive sudo, on destructive CLIs, and, each
converts a narrow question into a blanket answer. Name the specific failure each one enables.

Cannot yet: Consistently reach for the scoped substitute in the moment; still knows the
substitute exists but types the blunt one under time pressure.

Observable: Uses at least sometimes, and can state the caveat that fetching
right before it defeats the protection.

Level 3, Treats the local machine as an environment.

Can do unaided: Enumerate what on your machine has reach into anything that matters, SSH keys,
Tailscale ACLs, tunnel configs, saved DB clients, cloud CLI sessions, and describe the blast radius
of that machine being wrong.

Cannot yet: Actively shrink that radius; the inventory exists but nothing has been separated,
scoped down, or moved behind a deliberate act.

Observable: Doesn't leave a production capable client open by default, and can tell you which
terminal tab is which without checking.

Level 4, Credentials are scoped by default.

Can do unaided: Keep dev/staging credentials in project files and production ones out of
casual possession, fetched on demand, short lived. Run a pre commit secret scanner on any repo with
a remote. Knows the standard leak sites: shell history, committed, cloud CLI config dirs,
editor state, CI logs, agent transcripts.

Cannot yet: Design credential flow for anyone else; still handles their own machine well but
hasn't made the safe path the default for a shared repo.

Observable: The accident case is boring, a leaked local credential means a dev database, not a
customer one.

Level 5, Runs agents on scoped authority.

Can do unaided: State which permission mode a session is actually in and why. Add explicit
allow/deny/ask rules instead of reaching for a blanket bypass. Use worktrees to isolate agent runs.
Knows bypass belongs in a container or VM, and that Auto mode's classifier is a different thing from
skipping checks entirely. Reviews what an agent did, not only the diff it produced.

Cannot yet: Reason about agent authority at the level of a shared repo or org policy, that's the
processes guide's territory.

Observable: The allowlist grows over time. Prompts get rarer because rules accumulated, not
because prompting got turned off.

Level 6, Undo reflex is built before it's needed.

Can do unaided: Branch by default even solo, commit early enough that the reflog has something to
recover to, run the SELECT with the identical WHERE before converting it to a DELETE, reach for
first. Can state the reflog's real limits, local only, and it expires.

Cannot yet: Consistently apply the same reflexivity to non git destructive surfaces (infra
teardown, bulk API calls, migration rollbacks) where the undo path is less obvious.

Observable: Mistakes cost seconds, not evenings, and consequently more experiments get tried.

Level 7, Never claims done without evidence.

Can do unaided: Hold a personal definition of done that requires an output actually looked at.
Distinguishes "the build passed" from "I hit the endpoint and saw the field." Treats an agent's
confident summary as a claim to check, not a result.

Cannot yet: Extend the standard to work you didn't do yourself, reviewing someone else's "done"
with the same rigor without it reading as distrust.

Observable: When asked "did you verify it?", produces the actual command and output rather than a
restatement of intent.

Level 8, Environments are artifacts, not tribal knowledge.

Can do unaided: Make a fresh clone runnable from one documented command. Commit lockfiles, pin
tool versions, keep linter/formatter/editor/agent config in the repo rather than the user profile.
Choose between mise/asdf, devcontainers, and Nix family tooling by stack rather than by fashion, and
say honestly when a README bootstrap section is enough.

Cannot yet: Migrate an existing team off a drifted, undocumented environment, the greenfield
case is solved, the retrofit isn't.

Observable: Rebuilding the machine or the droplet is an afternoon, not an archaeology project.

Level 9, Habits survive contact with policy.

Can do unaided: Join an org with real controls and lose almost no velocity, because the loop was
already built on scoped approvals and reversible steps. Can classify each personal habit as
transfers / doesn't. Disagrees with a control by naming the risk it protects, proposing a cheaper
alternative, and accepting no.

Cannot yet: Set the norms themselves; still operating well inside someone else's system rather
than designing one.

Observable: Raises the risk out loud, "this path lets me do X unreviewed, is that intended?", rather than quietly using it or quietly avoiding it.

Level 10, Sets norms people don't route around.

Can do unaided: Design tooling defaults for a team where the compliant path is the fast path, on demand credentials that beat a on convenience, allowlists covering the commands people
actually run, bootstrap scripts that install the hooks. Ranks battles by irreversibility and says
plainly which controls are load bearing and which are preference. Keeps break glass paths documented
and logged instead of forbidden.

Cannot yet: N/A, at this level the failure mode isn't missing skill, it's accumulating controls
faster than they earn their keep. Watch for that instead.

Observable: New engineers adopt the defaults without being told, and nobody has invented a shadow
workflow to get around them. The controls that exist are few enough that people can name them all.


Part 3. Concepts.

Concepts, Dev Tooling Hygiene.

Speed is not the problem. Moving fast on solo projects is a real skill and this guide will never
ask you to give it up. The argument here is economic, not moral: a small number of tooling habits
are free to build now and expensive to retrofit later. The expense is not paid while you are
prototyping, it is paid at the cutover, the day your habits meet someone else's policy. A staff
engineer put it plainly: "if your entire dev workflow is 'yolo' dependent, it will be very painful
to cut over." Every reflex you build on, on plain, on a
prod credential sitting in a two directories from your editor, is a reflex you will have to
unlearn under deadline pressure inside an org that will not let you keep it. Building the habit now
costs minutes. Unlearning it later costs weeks, and it costs them at the worst possible time, during onboarding, during an audit, during an incident.

The second half of the argument is that the list is short. This is not "adopt every control ever
invented." It is roughly: don't build reflexes on bypass flags, don't hold credentials you don't
need, keep your undo path intact, and verify before you claim. Nearly everything else is contextual, a solo prototype genuinely is not a bank, and treating it like one is its own waste. This guide is
explicit at every rung about which habits are universal and which are situational, so you can spend
your hygiene budget where it actually returns.

Companion guides. This one is about the daily tooling habits of one engineer at the keyboard, what runs on your machine, with what authority, and what that trains into your fingers. For
reviewing code an AI already wrote, see hardening AI generated code.
For governing agents at org scale, see processes. For the rule catalogue
itself, occupational hazards; for branch and history mechanics,
git workflow; for secret storage and rotation,
secrets management; for the sanctioned human path into production,
production access discipline; for the shape of
environments themselves, environments.

Rung 1, Beginner Hygiene Is an Economic Argument, Not a Moral One.

Cluster: Framing and cost model
Handle: Write down the three fastest things you currently do that a real org would forbid. Don't change them yet, just name them.

The useful mental model is cutover cost. Every workflow habit has a price tag that is invisible
while you work alone and becomes visible the moment a policy, a teammate, or a scale threshold
arrives. A habit built on a bypass flag has a high cutover cost because the flag is the load bearing
part: remove it and your entire loop stalls, because you never built the allowlist, never learned
which prompts were the meaningful ones, never developed a sense for which actions deserve a
second's thought. A habit built on scoped approvals has near zero cutover cost, the org's policy
just replaces your policy and nothing about your day changes. Same speed today, wildly different
price later. That asymmetry is the whole guide.

The other half of the frame is recoverability, which is orthogonal to speed. Fast and reversible
is excellent and you should do more of it. Fast and irreversible is the only category worth
worrying about: a dropped production table, a force pushed branch nobody else had, a leaked key
already scraped by a bot. Sort your actions on that axis rather than on how careful they feel. Most
of what you do on the droplet is recoverable in minutes. A handful of things are not, and those are
the only ones that need ceremony. Honest caveat: this rung is universal framing but not universal
practice, the specific controls that follow are worth different amounts to a solo prototype than
to a regulated shop, and this guide will keep saying so.

Rung 2, Novice The YOLO Catalogue.

Cluster: Affordances and substitutes
Handle: Pick the one skip the check flag you type most often and find its scoped substitute this week.

There is a family resemblance across every "just skip the check" affordance: skip permission modes
on AI coding agents, disabling TLS verification to get
past a cert error, reflexive sudo, / on destructive CLIs, and
disabled lint rules to ship, and installs. Each one is reasonable in the moment,
because each one removes friction that is genuinely in your way right now. That's why they're
sticky. The problem is that they are all the same shape, they convert a specific, narrow question
("may this one thing happen?") into a blanket answer ("everything, yes"), and the blanket answer is
what your fingers memorize.

The productive move is not abstinence, it's substitution. Almost every item in the catalogue has a
scoped equivalent that costs the same keystrokes: instead of (with
the honest caveat that a immediately beforehand quietly defeats its protection); a
per command allowlist entry instead of a global permission bypass; a pinned checksum or a package
manager instead of piping a URL into a shell; fixing the one type error rather than turning the
check off; sudo on the one command rather than a session you forget you're in. The
substitute is not slower, it just answers a narrower question. That narrowness is the entire
transferable asset.

Rung 3, Novice Your Machine Is an Environment.

Cluster: Local trust boundary
Handle: List what on your laptop can reach the droplet or a production datastore right now, SSH keys, tunnel configs, Tailscale ACLs, saved DB clients.

Developers instinctively treat "local" as outside the system, a scratchpad, not an environment.
But your laptop has installed software, running daemons, network reach, and credentials, which is
exactly the definition of an environment; it's just one with no change control and no monitoring.
With Tailscale and Cloudflare tunnels in the picture, local reach isn't even bounded by what's on
your network, a machine in a coffee shop can hold a stable, authenticated path to a droplet. That
is a fine setup. It just means the honest question is not "is my laptop secure" but "what is the
blast radius of this machine being wrong", wrong meaning compromised, or just you typing the right
command in the wrong terminal tab.

The organizing principle is that your local box should be able to destroy nothing that matters.
That's achievable without slowing anything down: prod database access that requires a deliberate act
rather than an already open client; a distinct shell prompt or terminal profile for anything touching
the droplet; separate SSH keys so revoking one doesn't mean re keying everything; backups that live
somewhere your laptop cannot delete. Contextual honesty: for a hobby droplet running your own
projects, "blast radius" means a weekend of rebuilding, and that may be a perfectly acceptable price.
The habit worth keeping regardless is knowing the radius, because the answer stops being cheap the
moment anyone else's data is behind that tunnel.

Rung 4, Intermediate Credential Hygiene at the Keyboard.

Cluster: Secrets on a developer machine
Handle: Grep your shell history for anything that looks like a token, then decide whether history should be recording those commands at all.

Credentials on a dev machine leak from a predictable set of places, and none of them is "the
password manager." They accumulate in files that got committed once and stayed in history;
in / where a one off lives forever; in
cloud CLI config directories like and; in editor and IDE workspace
settings; in browser session stores; in CI logs that echoed an env var; and increasingly in agent
context, a transcript where you pasted a key so the model could debug an auth failure. Anthropic's
own tooling now treats reading those exact locations as a sensitive data category, which is decent
independent evidence that this is a live risk surface and not a stale checklist item.

Two habits do most of the work. First, default to non production scoping: the credential sitting
in your project's should be a dev/staging one, so that the accident case is boring. Second,
make the production credential something you cannot casually possess, issued on demand, short
lived, fetched from a manager at the moment of use rather than persisted where a wildcard glob or an
agent's file read can find it. On the detection side, mature setups run layers rather than a single
tool: something fast locally at commit time (Gitleaks is the common choice), something deeper or
verification capable on a schedule (TruffleHog can make live calls to check whether a found
credential is still active), and platform push protection as a backstop. Contextual: a solo repo
with no remote needs approximately none of this; the moment there's a remote, a pre commit scanner is
minutes of setup against an unbounded downside. Depth on storage and rotation lives in
secrets management.

Rung 5, Intermediate Agentic Workflow Hygiene.

Cluster: Running AI agents safely
Handle: Look up which permission mode you're actually defaulting to, and move one habitual approval into an explicit allowlist rule instead.

This is the rung that matters most for how you actually work. The dated framing is that agent
permissions are binary, prompt for everything, or skip everything. That's no longer true. Claude
Code exposes six modes, and the interesting fact is that the middle of the range got much better:
alongside manual (read only baseline, everything else prompts), edit automatically (auto approves
edits and common filesystem commands inside your working directory, still prompts for protected
paths), plan (read only investigation until you approve), and the locked down CI oriented mode that
auto denies anything not explicitly allowed, there is now Auto mode, everything runs without
prompting, but a separate classifier model reviews each action first and blocks scope escalation,
unrecognized infrastructure, and actions that look driven by hostile content the model just read.
That is a genuinely different thing from bypass, and it is the documented answer to "I want fewer
prompts." Bypass (, equivalently )
skips essentially everything including writes to protected paths, and the docs are unambiguous that
it belongs in an isolated container or VM, not on your daily driver.

Underneath the modes are the mechanisms that actually transfer to any org: allowlisting instead of
disabling. permissions.allow / / rules in or
take patterns like or, deny always beats
allow, and a content scoped ask rule can force a prompt on something like a push even when the rest
of the session runs unattended. Two design details are worth internalizing because they reveal the
threat model: protected paths (, shell rc files, and friends)
can't be auto approved by allow rules at all, the check runs first, and is
ignored if it appears in a project settings file, specifically so a repo can't grant itself more
authority than you gave it. There's also a separate sandboxing layer (; Seatbelt on macOS,
bubblewrap on Linux/WSL2, note native Windows isn't supported, so on your box that means running
under WSL2), with filesystem writes confined to the working directory and network access requiring
explicit domain allowlisting. Same conceptual tiers exist across the tool landscape, an ask first
baseline, a classifier or policy gated middle, and an unattended mode every vendor warns to contain, though the exact flags differ and are worth checking in first party docs rather than blog posts.
And review actions, not just diffs: git worktrees give each agent run an isolated tree, which makes
"what did it actually touch" a cheap question to answer. See
hardening AI generated code for what to do with the
output once you have it.

The order of checks is the threat model: deny and protected paths win before mode ever matters.

Rung 6, Intermediate Reversibility at the Keyboard.

Cluster: Cheap mistakes
Handle: Adopt one dry run first pattern, run the SELECT with the identical WHERE clause, confirm the row count, then convert it to the DELETE.

Reversibility is the habit that buys the most speed, which is why it's the easiest sell. If every
mistake costs thirty seconds, you can afford to make more of them, faster. The local moves are
small: work on a branch even solo so main stays a known good point; commit early and often so the
reflog has something to recover to; use worktrees so an experiment doesn't contaminate your working
tree; reach for / / before the real invocation; put a LIMIT on a query
before you trust the WHERE. Notably, the same list shows up as blocked by default in Claude Code's
auto mode, force push,
amending a pushed commit, which is a useful signal about which operations engineers most reliably
regret.

The reflog deserves an honest caveat rather than a blanket "git never loses anything." It recovers
commits after a bad reset or force push while they're still in the local reflog, roughly 90 days
for reachable objects, 30 for unreachable, and it is local machine only, so it does nothing for work
you never had locally, and nothing after a fresh clone. Treat it as a real safety net with a real
expiry, not as a reason to skip the branch. Universal habit: build the undo reflex before you need
it, because the moment you need it is the moment you're panicking and typing fast. More in
git workflow.

Rung 7, Advanced The Verification Habit.

Cluster: Evidence before assertion
Handle: Define your personal "done" in one sentence, and make it include an output you actually looked at.

"It should work" is the phrase that precedes most incidents, and it's a phrase AI assisted workflows
produce at industrial volume, an agent's confident summary reads exactly like a verified result.
The habit is boringly mechanical: run the thing, read the output, and check the specific box you
believe you checked. Not "the build passed" but "the build passed and I hit the endpoint and saw
the new field." Not "the migration ran" but "the migration ran and the row count matches what the
dry run predicted." The gap between those two sentences is where nearly every "but it worked
locally" story lives.

What makes this a hygiene item rather than a testing item is that it's about your personal
definition of done, not the team's CI gates. A useful formulation: I do not say a thing is done
until I have seen evidence I could show someone else. That standard is cheap while you're already in
the terminal and expensive to reconstruct an hour later, which is the same economic shape as the rest
of the guide. It also transfers perfectly, every org you'll ever join wants this, none of them will
have to teach it to you, and it's the single habit most likely to make you visibly trustworthy in
your first month. Testing depth lives in testing strategy.

Rung 8, Advanced Reproducibility and the Shared Baseline.

Cluster: Environment as an artifact
Handle: Pick one active repo and make a fresh clone runnable from a single documented command, then actually try it.

"Works on my machine" is a hygiene failure wearing a joke's clothing. The underlying issue is that
your environment is an undocumented dependency of your code: a node version, a global CLI you
installed a year ago, an env var living only in your shell profile. Solo, this is invisible until
you rebuild your machine or your droplet drifts from your laptop. The cheap first moves are
lockfiles that are actually committed (pnpm makes this easy and you're already there), pinned
tool versions, and tooling config, linter, formatter, editor settings, agent settings, living in
the repo rather than in your user profile, so the repo carries its own rules.

Beyond that there's a real spread of approaches and no consensus winner as of 2026, so choose by
stack rather than by fashion: mise/asdf style version managers for simple single language
projects; devcontainers when the team already lives in VS Code or Codespaces and wants
container backed parity; Nix flakes when you need reproducibility down to libc and can absorb the
learning curve; Devbox as a gentler wrapper over Nix. Contextual honesty: for a one person side
project, a committed lockfile plus a three line README bootstrap section captures most of the value,
and reaching for Nix is over engineering. The universal part is much smaller, a fresh clone should
build without tribal knowledge. See environments and
docker.

Rung 9, Expert Working Inside Someone Else's Rules.

Cluster: The cutover
Handle: For each habit in your daily loop, write "transfers" or "doesn't", that list is your onboarding risk register.

This is the rung the whole guide has been paying forward to. Joining an org with real policy means
some things you do daily simply stop being available: no direct SSH to prod, no standing database
credential, no unattended agent runs on a machine with network reach, mandatory review before merge.
If your loop was built on scoped approvals and reversible steps, this changes almost nothing, the
org's guardrails slot into the place your own habits already occupied. If it was built on bypass,
you spend your first month rebuilding your workflow while also trying to look competent, which is
the expensive scenario the source teaching is warning about.

The second skill here is disagreeing productively with a control you think is wrong, and some will
be wrong, or at least badly calibrated. The move is to argue the risk the control is protecting
against, propose the alternative that addresses the same risk more cheaply, and accept the answer if
it's no. What you don't do is route around it quietly, because the person who routes around a
control is the person nobody can trust with the next one, and because routing around it destroys the
evidence that the control was miscalibrated in the first place. Being the person who raises the
risk, "this deploy path lets me do X unreviewed, is that intended?", is disproportionately
career valuable and costs one message. More on the sanctioned paths in
production access discipline, and on the arguing part
in engineering communication.

Rung 10, Master Setting the Standard.

Cluster: Norms for other people
Handle: Take one control you'd want a team to follow and make the compliant path faster than the non compliant one.

At this rung you're deciding what other engineers' fingers memorize, and the governing rule is that
a control people route around is worse than no control at all, it produces false confidence at
the top of the org while the actual behavior drifts underground. So the design goal is never
"enforce more," it's "make the safe path the fast path." A prod credential that takes twenty seconds
to fetch on demand beats a policy forbidding standing credentials, because the first one wins on
convenience and the second one loses to a file. An allowlist that covers the eighty percent
of commands people actually run beats a blanket approval requirement that trains everyone to click
yes without reading. Defaults do more work than rules: the settings file that ships in the repo
template, the devcontainer that's already there, the pre commit hook installed by the bootstrap
script.

The failure mode at this rung is becoming the process police, accumulating controls faster than
they earn their keep, and spending your credibility on the small ones. Pick the battles by
irreversibility: fight hard for the things that can't be undone (production data, credential
exposure, destroyed history) and stay relaxed about the rest, including things that look untidy but
are recoverable. Be explicit with your team about which is which, because "everything matters
equally" is functionally the same message as "nothing does." And leave the escape hatches visible
and logged rather than forbidden, people will need them, and a documented break glass path is the
difference between a known exception and a shadow workflow. See
staff level thinking and
working in engineering teams.


Part 4. High Level Lesson.

Dev Tooling Hygiene: The Habits Your Fingers Are Learning Right Now.

Orientation.

Here is the whole argument in one sentence: every habit you build at the keyboard is either free to transfer or expensive to unlearn, and the difference has nothing to do with how careful it feels in the moment.

You work fast. You run agentic workflows in Claude Code most of the day, you have a DigitalOcean droplet you administer yourself, you route traffic through Cloudflare tunnels and Tailscale, and you ship solo projects at a pace that would be a full team's sprint somewhere else. None of that is the problem this guide is worried about. Solo speed is a real asset, not a phase you need to grow out of, and nothing here asks you to slow down for its own sake.

The piece of advice this guide expands comes from a staff level engineer talking about what happens when a fast solo developer joins, or scales into, an environment with actual change control. The load bearing line is: if your entire workflow depends on skipping the checks, the day you can't skip them anymore is going to hurt. Not because skipping checks is immoral. Because your hands have practiced a motion that the new environment refuses to let you make, and now you're relearning muscle memory under a deadline, in front of new coworkers, while also trying to look competent.

That reframes the whole question. It's not "are you being safe enough." It's "which of your current habits are portable, and which ones are secretly a bet that you'll never have to work anywhere else." A few examples of what that split looks like in practice: SSH ing straight into a production box is a habit that only works where nobody's watching and nothing's audited, the moment you're in an org with a bastion host and session recording, that reflex has nowhere to go, and you have to build a new one from scratch under observation. A standing production database credential sitting in a file on your laptop is the same shape of problem, convenient today, and the exact thing a security review will flag on day one somewhere else. in Claude Code is the newest member of this family: it feels like the "just let me work" setting, and it is, right up until you're on a team where an agent running unattended with full tool access is simply not an option, and the workflow you built your whole practice around doesn't exist anymore.

The alternative isn't ceremony for its own sake. It's building the same speed on a different foundation, one where the fast path and the safe path are the same path, so there's nothing to relearn later. That's what "hygiene" means in this guide: not caution, not slowness, just habits that are as fast today as the risky version and don't evaporate when the rules change.

Two things this guide is not. It is not a checklist of everything an engineer should ever do, see for that catalogue. And it is not about reviewing what an AI produced, which is its own discipline covered in. This is narrower: what runs on your machine, with what authority, and what that trains into your fingers, session after session.

The guide has ten parts, one per rung, moving from the cheap philosophical reframe up through the actual skills of reversibility and verification, and ending with what it looks like to hold this stuff for a whole team instead of just yourself. Each part stands alone if you want to jump around; together they're a short course you can have read to you.

Part 1, Hygiene Is an Economic Argument, Not a Moral One.

Start with the model, because everything else in this guide hangs off it. Any habit you build while working solo sits somewhere on an axis from reversible to irreversible, not from careful to careless. Those two axes get confused constantly, and the confusion is where the moralizing creeps in. A habit can feel careful, you double checked the command, you read the diff, you were paying full attention, and still be irreversible, in the sense that if it goes wrong there is no path back. Conversely a habit can feel reckless and be perfectly reversible: firing off a command with the agent on a wide open permission mode, on a disposable branch, in a repo with a clean reflog, is fast and loose and also completely fine, because nothing about it is one way.

The only axis worth spending attention on is the second one. Ask, for any given action: if this goes wrong, what does it cost to come back from it? If the honest answer is "thirty seconds, I revert the commit" or "nothing, it's a scratch branch," then move as fast as you want, there is no economic argument for slowing down. If the honest answer is "I'd have to explain to someone why the production database is missing rows," or "there's no undo for this," that's the one moment worth a beat of ceremony, and only that moment.

Here's the part that makes this an economic argument rather than a moral one: some habits are free to build the reversible way, right now, at your current speed, and only become expensive later if you build them the irreversible way instead. Committing before trying something risky costs you nothing, it's one command, and it happens to also be a insurance policy. Running a SELECT with the exact WHERE clause you're about to turn into a DELETE costs you the time it takes to read a row count, which is close to zero, and it happens to also be the thing that catches the typo. These aren't slow you down safety habits. They're free options you're either taking or leaving on the table.

Compare that to the habits built on bypass. is fast today and it's only fast because it defers a cost to later, the cost of having built a workflow that has no other gear. That's the whole difference between "hygiene" and "caution": hygiene is picking the version of a habit that happens to be reversible when the reversible version is equally fast. Caution is slowing down because something feels risky. This guide is arguing for the first thing, never the second.

One honest admission up front: not everything in a dev practice is worth this treatment. Whether you use tabs or spaces, whether you write comments before or after the function, whether you keep a personal TODO file, all contextual, all fine to decide by taste, none of it belongs on a "short list of habits that matter." The list that follows is short on purpose. It's the habits where the cutover cost is real and where building them now costs you nothing you'd miss. Everything else in your practice, keep doing however you like.

The only fork that matters is reversibility, not how careful the action feels.

Part 2, The YOLO Catalogue.

"YOLO" workflows aren't one thing, they're a family of affordances that all do the same trick: they convert a question that should get asked every time into a blanket answer your fingers memorize once and never reconsider. Once you see the shape, you'll notice it everywhere, not just in agent permission flags. Here's the roster, with why each one feels reasonable, what it actually enables, and a substitute that costs about the same number of keystrokes.

Agent permission bypass. (equivalently, permission mode set to bypass) tells Claude Code to stop asking before file writes, command execution, or network calls. It feels reasonable because the prompts genuinely do slow you down when you're deep in a long agentic session and you trust the plan. What it enables: an agent that reads something hostile off a webpage or a file mid task now has an unsupervised path to act on it, with none of the built in checks that catch scope escalation. The scoped substitute is Auto mode, a real middle tier, not a compromise, where a separate classifier reviews every action before it runs and specifically blocks things that escalate scope or target infrastructure it doesn't recognize. It's covered in depth in Part 5 and in. Feels reasonable after a rebase, when you know your branch is right and you just want the remote to match. What it enables: silently overwriting a teammate's push that landed between your last fetch and now, with no warning. The substitute, checks that the remote hasn't moved since you last looked at it before it will push, same keystrokes, same result when you're right, a hard stop when you're not. One honest caveat worth carrying: if you run right before the force with lease push, you've just updated your own view of the remote and silently defeated the protection. The lease only protects you if you haven't just re synced your assumption about what's there.

/. Skips pre commit and pre push hooks, linting, tests, secret scanning, whatever your hooks do. Feels reasonable when the hook is being annoying about something you know is fine. What it enables: it's an escape hatch with no scoping, it skips everything the hook does, not just the one check bothering you. There isn't a great universal substitute here beyond knowing exactly what you're skipping and fixing the hook if it's wrong often enough to be tempting; if a specific check is consistently a false positive, that's a signal to fix the hook, not to build a habit of routing around it.

Disabled TLS/cert verification., or the equivalent flag in whatever HTTP client you're using. Feels reasonable when you're hitting a self signed cert on your own droplet or a local dev proxy. What it enables: if that env var or flag leaks into a context talking to anything else, a real API, a webhook, a payment processor, you've silently disabled the one thing that stops a man in the middle. The substitute costs the same effort: add the self signed cert to your trust store once, or scope the flag to the exact request that needs it instead of setting it as a standing environment variable.

Reflexive sudo. Typing sudo before a command that failed, without reading why it failed. Feels reasonable because it usually works. What it enables: running things with elevated privilege that didn't need it, including scripts you haven't fully read. The substitute is the same speed: read the permission error once, run the one command that actually needs elevation, and don't let sudo become a reflex for "make the red text go away."

/ on destructive CLIs. Auto confirming prompts on package managers, cloud CLIs, database tools. Feels reasonable in a script you'll run many times and don't want to babysit. What it enables: the one time the tool is about to do something you didn't expect, delete a resource, overwrite a config, you've pre committed to saying yes to it. The substitute: is fine in an idempotent script you've already dry run once; it's a bad habit as a reflex on a command you're typing live for the first time.

Silenced type errors and lint warnings., disabling a lint rule inline. Feels reasonable when the tool is wrong about your intent and you need to move on. What it enables: the check goes away permanently for that line, not just this once, the next person (including future you) never sees the warning again, even if the code around it changes in a way that makes it a real bug. The substitute is scoping the suppression as narrowly as the tool allows and, ideally, leaving a one line comment on why, same keystrokes, and it stops the suppression from outliving its reason. Piping a remote script straight into a shell to install something. Feels reasonable because it's the copy pasteable one liner every tool's README gives you. What it enables: you're executing arbitrary code from a URL with no chance to read it first, and no pin on which version you're getting, the script can change between when you read the README and when you run it. The substitute costs one extra step: download the script, skim it, then run it, or better, use the package manager's proper installer that pins a version.

The pattern across all seven: each one takes a decision that's supposed to get made per instance and converts it into a standing default. The scoped substitute almost never costs meaningfully more time. That's the whole pitch of this guide in miniature, the free version and the expensive version usually type out to about the same number of characters.

Part 3, Your Machine Is an Environment.

You already think in terms of environments, you have local, you have staging if the project warrants it, you have the droplet running production. The habit worth building is noticing that your laptop belongs on that list too. It's an environment with installed software, background daemons, live network reach, and stored credentials, the same ingredients as any server you'd call an environment, except it has no change control, no monitoring, and no one reviewing what runs on it. That's not a flaw in your setup; every developer's laptop is like this. It's just worth naming, because "is my laptop secure" is the wrong question to be asking about it.

The right question is: what's the blast radius if this machine is wrong? Not "will it get compromised", assume for a second that it could be, through a bad dependency, a malicious VS Code extension, a compromised MCP server, an agent that got tricked by something in a file it read. Given that, what could it actually reach and destroy? For you specifically, that's not a hypothetical, your Tailscale network gives any process on your laptop a path to every other machine on your tailnet, and your Cloudflare tunnels mean local reach isn't bounded by your local network at all. A process running on your laptop with the wrong reach doesn't just threaten your laptop; it potentially threatens the droplet, and whatever's behind the tunnel.

This is where "your machine is an environment" earns its keep as a frame: you wouldn't give a CI runner standing write access to your production database "just in case it's useful," and the same logic applies to your own laptop. The laptop should be able to destroy nothing that matters, not because you don't trust yourself, but because the whole point of an environment boundary is that it holds even when something inside it goes wrong in a way you didn't anticipate.

None of the moves here cost real time. Separate keys for separate purposes, a key that can deploy to the droplet doesn't need to also be the key that reads your personal email, and if one leaks you're only rotating the blast radius it actually had. Distinct terminal profiles or shell contexts for "casual local work" versus "I am now doing something to the droplet" mean you never fat finger a command meant for one context into the other, even something as simple as a different prompt color for an SSH session onto the droplet versus a local shell pays for itself the first time you almost typed something in the wrong window. And backups that live somewhere the laptop itself can't delete, pushed to the droplet, or to a cloud target your local user doesn't have delete rights on, mean that whatever goes wrong locally, including "I deleted the wrong directory," doesn't take the backup down with it.

The unifying principle: draw the boundary around the laptop the same way you'd draw it around any environment you didn't fully trust, then make sure that boundary actually holds for the things that would hurt if it didn't. Cross reference: this is the same shape of question asks about staging versus production, just applied one level closer to you than you're used to thinking about.

Local reach isn't bounded by the local network, a wrong process on the laptop has several live paths out.

Part 4, Credential Hygiene at the Keyboard.

Credentials on a dev machine don't arrive in one place, they accumulate in a handful of predictable spots, most of them places you weren't thinking of as "credential storage" when you put something there. Shell history quietly keeps a plaintext copy of any secret you ever typed on a command line, including ones you meant to paste somewhere else. files get committed by accident constantly, usually because a was set up after the first commit, not before. Cloud CLI config directories, and their equivalents, hold long lived credentials by design, which is exactly why they're worth knowing you have. Editor and IDE state, browser session stores, and CI logs that echo environment variables during a debug run are all quieter versions of the same problem. And now there's a newer entry on the list worth naming explicitly: agent transcripts. A Claude Code session log is, functionally, a record of everything the agent read and typed on your behalf during that session, if it read a file or typed out a credential while debugging something, that transcript now holds it too. It's telling that Claude Code's own current tooling treats exactly these locations, SSH keys, cloud credential directories, browser profiles, shell history, session transcripts, as sensitive by default, subject to its own blocking rules. That's not a coincidence; it's the same list because it's the same real risk surface.

Given that credentials leak sideways into all these places basically by accident, two habits do almost all the useful work, and neither one is about scanning harder.

The first is: default every project's credentials to non production, so the accident case is boring. If the file that gets accidentally committed, or the value that ends up in shell history, or the string an agent transcript captures, is a sandbox key or a scoped read only token, then the worst version of the accident is an annoyance, you rotate a key that couldn't have done much anyway. If that same accident involves a standing production credential, the worst version of the accident is a genuine incident. You don't control whether the accident happens; you control which credential is sitting there waiting to be caught in it.

The second is: make the production credential something you cannot casually possess. This is really the same idea as "SSH ing straight into prod is a red flag" and "a standing prod DB credential on your machine is a red flag" from the source teaching, generalized. The fix isn't "be more careful with the prod credential", careful doesn't scale, and it's exactly the habit that breaks under deadline pressure. The fix is structural: the credential that can touch production shouldn't be sitting in a config file at rest on your laptop at all. It should be something you request when you need it and that expires shortly after, so there's never a long window where a leak of "whatever's currently on my machine" includes something that matters. This is the deep end of a habit this guide comes back to at the org level in Part 10, on demand credentials that beat a file on convenience, not just on safety.

On scanning specifically, the current standard is layered, and it's worth knowing the layers even for a solo repo, because the honest scoping question is which layers are worth it at your scale. Gitleaks is the fast local layer, cheap enough to run as a pre commit hook or a CI step without anyone noticing the time cost, and it catches the pattern shaped stuff (API key formats, common token shapes) before it ever leaves your machine. TruffleHog sits a layer deeper and is notable for actually verifying whether a found credential is live, calling the provider to check, rather than just pattern matching a string that looks like a key, which cuts down on false positive noise in a way that matters once a repo has real history to scan. GitHub's own push protection is a platform level backstop that can block a push containing a recognized secret pattern before it lands at all, which is worth turning on regardless of what else you're running, since it costs you nothing and catches the case where everything upstream missed it. For a solo repo, the honest answer is: Gitleaks as a pre commit hook is cheap enough to always be worth it, and the deeper layers, scheduled TruffleHog runs, a SaaS tier scanner, earn their keep once a repo has collaborators or handles anything that would actually hurt if it leaked. You don't need the full stack on every side project; you need to know which layer you're skipping and why that's currently fine.

More depth on where secrets live and how to keep them out of a repo in the first place.

Part 5, Agentic Workflow Hygiene.

The framing that "AI agent permissions" means a binary choice between "ask me every time" and "let it do anything" is out of date, and it's worth retiring that mental model specifically because the retired version is what makes bypass feel like the only fast option. The real range in Claude Code, as of current docs, is six modes plus a separate sandboxing layer plus per command allow/deny/ask rules, and the useful middle of that range is wide enough that you rarely need the extreme end.

Manual mode is the true baseline: reads happen freely, everything else prompts. Edit automatically mode auto approves file edits and common filesystem operations inside your working directory, while still prompting for anything that reaches outside it or touches a protected path. Plan mode is read only investigation with an explicit approval gate before anything gets written, useful specifically for the kind of task where you want to see the whole intended change before any of it happens. There's a dontAsk mode built for CI, which auto denies anything not explicitly allow listed, the opposite failure mode from bypass, and a useful one to know exists if you ever wire an agent into a pipeline. And then there's Auto mode, which is the one worth understanding in detail, because it's the actual answer to "I want speed without babysitting every prompt, but I also don't want bare bypass."

Auto mode lets actions run without a prompt, but a separate classifier model reviews every action first and specifically blocks anything that escalates scope beyond what the task implied, targets infrastructure it doesn't recognize as part of the task, or looks like it's being driven by something hostile the agent read off a page or out of a file rather than by your actual instruction. That last case is the one worth sitting with: it's built specifically for the scenario where an agent reads a webpage or a file containing an embedded instruction trying to redirect it, and it's designed to catch exactly that pivot before it turns into an action. This is meaningfully different from bypass, which is why the docs don't treat them as points on the same spectrum, bypass mode skips essentially everything including protected path writes; Auto mode still has a reviewer in the loop, it's just not you personally clicking a button each time.

Bypass mode still exists and still has a legitimate use: it's the right choice inside a container or a VM with no meaningful blast radius, where "the agent can do anything in here" is fine because "in here" is disposable and isolated. The documentation is explicit that this is where it belongs, not as a daily driver on your main machine, where "in here" is your actual laptop with actual Tailscale and tunnel reach.

The transferable mechanism underneath all of this, and the one that actually replaces the instinct to just turn permissions off, is allowlisting. Instead of disabling the check, you scope it: permissions.allow, and rules in a settings file let you say, in effect, "these specific commands never need to prompt, this specific pattern always needs to prompt no matter what mode I'm in, and deny always wins if a rule conflicts." That last part matters, a deny rule beats an allow rule even in modes that would otherwise auto approve everything, which means you can carve out "never do this without asking" exceptions that hold regardless of what mode you're in for the rest of the session. A content scoped ask rule on something like a git push pattern will force a prompt even under Auto mode's classifier driven auto allow, specifically because some actions are worth a human glance no matter how well behaved the agent has been so far.

Protected paths are worth knowing about because they're evidence of where the threat model actually sits: things like, project settings, shell rc files, and package manager configs can't be auto approved for writes except in bypass mode, and critically, your own allow rules don't override that, the protected path check runs before your allowlist is even consulted. The same logic shows up in a smaller way with the auto mode default restriction: a project's own cannot grant itself Auto mode, that has to come from your user level settings or an org policy. Both of these exist for the same reason: they stop a repo (or an agent working inside a repo) from being able to grant itself more trust than the person who owns the machine actually gave it.

Sandboxing is a separate, complementary layer worth knowing is there even if you don't reach for it daily, it's Anthropic's own built in isolation for the Bash tool, distinct from the permission mode question entirely, and it constrains what a command can touch (filesystem writes limited to the working directory and a session temp dir, network access requiring explicit domain approval) regardless of which permission mode you're running in. On Windows this only works under WSL2, which is worth knowing before you go looking for it.

The last habit worth naming here is about how you review agent work at all: reviewing the diff at the end tells you what changed, but not what the agent tried, read, or reached for along the way. An isolated worktree, a full working copy on its own branch, separate from your main checkout, lets an agent operate freely inside a genuinely bounded space while you keep your primary workspace untouched, and lets you inspect the whole session's footprint, not just the final diff, before any of it merges back. This is worth doing not because you distrust the agent specifically, but because "review the diff" and "review what happened" are different questions, and only one of them tells you about a scope escalation that got caught, backed out, or worked around mid session. Full detail on the mode landscape, allowlist syntax, and worktree review pattern lives in; the general discipline of governing agents across a team rather than at your own keyboard is a distinct topic in.

Six real modes, not two, bypass is the far end of a spectrum, not the only fast setting.

Part 6, Reversibility at the Keyboard.

Reversibility isn't the opposite of speed, it's a feature that produces speed, because a mistake that costs thirty seconds to undo is a mistake you can afford to make more often, faster, without the cost of double checking every step before you take it. That's the whole pitch: the more reversible your working steps are, the less thinking before acting you owe each individual step, because the cost of being wrong is already low.

The habits that build this, concretely: commit before trying something you're not sure about, even solo, even on a branch nobody else will ever see, a commit is a free checkpoint, and the two seconds it costs is nothing against the value of having something to back to. Branch even when you're the only person touching the repo; a branch costs one command and means an experiment that goes sideways never touches the line you actually care about. Worktrees take this further for anything substantial, a separate working directory tied to a separate branch means an experiment and your main line of work are physically different folders on disk, so there's no chance of half finished exploratory changes bleeding into the thing you're not experimenting on.

Dry run before the real invocation wherever the tool offers it, most deploy tools, most infrastructure CLIs, most bulk rename or bulk delete utilities have some flag that shows you what would happen without doing it. That flag existing and being unused is a common way people find out the hard way what a command actually does. And the database version of this same habit, worth having as a completely automatic reflex: before you turn a query into a DELETE or an UPDATE, run the identical WHERE clause as a SELECT first, look at the row count, and only then make the edit that turns it destructive. If the SELECT returns three rows and you expected one, you've just caught the bug before it was unrecoverable, for the cost of one query you were going to write anyway in slightly different form. The same move works with LIMIT on anything you're about to run against a predicate you're not fully sure of, cap it small, look at what it actually matches, then remove the cap once you trust it.

The reflog deserves an honest, un hyped treatment, because it gets oversold as a universal safety net and it isn't one. can recover commits after a bad or a bad force push, but only under real conditions: the commit has to have existed in your local repo at some point (a fresh clone has no reflog history for anything it never had locally), and the entries expire, roughly ninety days for commits still reachable from some ref, thirty for ones that aren't reachable from anywhere. It's also strictly local; it lives in your directory and doesn't travel with a clone, doesn't help a teammate, and doesn't survive you nuking the repo and re cloning it. Treat it as a real safety net for "I just did something dumb in the last few minutes on this machine," not as an excuse to skip the cheap upstream habits, it's the backstop, not the plan.

One more useful signal, specifically because it comes from an unrelated source pointing at the same conclusion: Claude Code's Auto mode blocks a specific list of git operations by default unless you explicitly instruct otherwise, hard resets, and restore against tracked changes, dropping or clearing the stash, force pushing, and amending a commit that's already been pushed or that the agent didn't just create itself. That list wasn't picked at random; it's Anthropic's own answer to "which git commands do engineers most reliably regret running without a second thought," and it lines up closely with the habits this section is arguing for by hand. When a tool built by people who study failure modes across thousands of sessions converges on the same list you'd build by intuition, that's worth treating as confirmation, not coincidence.

Deeper coverage of branch and worktree discipline as a standing practice, independent of the AI agent angle: and the base mechanics in.

Part 7, The Verification Habit.

"It should work" is the single most common sentence right before an incident, and it's gotten more dangerous rather than less in an AI assisted workflow, because an agent's confident written summary of what it did reads exactly the same whether the thing actually worked or not. A paragraph that says "I ran the migration, updated the endpoint, and confirmed the response includes the new field" is indistinguishable, on the page, from the same paragraph written by an agent that ran the migration, updated the endpoint, and never actually checked the response. Both read as done. Only one of them is.

The habit that fixes this is mechanical, not attitudinal, it's not about being more skeptical in some vague sense, it's about a specific, repeatable action: run it, read the actual output, and check the specific thing you believe you checked. Not "the build passed" as a standalone claim, "the build passed, and I hit the endpoint, and I saw the field in the response body." Each clause in that sentence is a thing you looked at, not a thing you assumed followed from the clause before it. A build passing tells you the code compiles; it tells you nothing about whether the endpoint returns what you think it returns. Those are different facts, and the sloppy version of "verification" collapses them into one because the first one was easy to check and the second one required actually running the request.

Frame this as a personal definition of done: something isn't finished until you have evidence you could show someone else, not a description of what should have happened, an actual artifact of what did happen. That's a genuinely cheap standard to hold yourself to while you're still sitting in the terminal with the context loaded and the command one keystroke away. It becomes expensive to reconstruct later, after you've moved on, after the terminal's scrolled past, after you're trying to remember whether you actually tested that or just believed the summary that said you did.

Of every habit in this guide, this is the one most likely to make you visibly trustworthy fast in a new environment, and it's worth naming why: a new team can't yet evaluate your judgment on unfamiliar code, but they can immediately tell whether "I verified X" means you ran something and read output, or means you're repeating back what a summary told you. The engineers who get trusted with more scope quickly are, disproportionately, the ones whose "done" reliably means done. It costs nothing extra to build that reputation, it's the same terminal session, just with the last step actually completed instead of assumed. Full treatment of this as a review discipline specifically for AI written output, the axis of "is what it says true" rather than "did I check my own work", lives in.

Part 8, Reproducibility and the Shared Baseline.

"Works on my machine" gets said as a joke, but it's really an undocumented dependency problem wearing a joke as a disguise. The dependency is real, a specific node version, a global CLI you installed a year ago and forgot about, an environment variable that's only ever been set in your shell profile, it's just not written down anywhere, which means it's invisible until someone else, or a future version of your own machine, doesn't have it.

The cheap first moves here cost almost nothing and catch most of the problem. A committed lockfile, whatever your package manager produces, in your case, pins the exact dependency tree so "it installed a slightly different version" stops being a source of mystery bugs. Pinning tool versions explicitly, rather than trusting whatever happens to be on the PATH, means a fresh checkout gets the same toolchain you were using when you wrote the code. And putting tooling configuration, linter rules, formatter settings, editor config, and now agent permission settings too, inside the repo rather than only in your personal environment means the project carries its own rules with it. A repo that ships its own alongside its lint config is really doing the same job for two different tools: making sure the next person, or the next machine, inherits the same behavior without having to be told about it verbally.

Beyond that baseline, there are four live approaches in active use in 2026, and no single one of them has won, which is genuinely fine to say plainly rather than picking a winner. mise (the current lightweight successor in the asdf lineage) and asdf itself handle simple, single or few language stacks well: a style file pins your runtime versions with almost no ceremony, though it doesn't give you OS level isolation, it's version pinning, not a sandbox. Devcontainers, the Microsoft authored spec now adopted broadly by VS Code and GitHub Codespaces, wrap the whole environment in a container defined by a devcontainer.json, the natural choice if your team is already living inside VS Code or Codespaces, since the tooling to consume it is already there. Nix flakes go the deepest, reproducing an environment down to the C library level, which is genuinely the strongest guarantee available, at the real cost of a steep learning curve that most solo projects don't need to pay. Devbox wraps Nix in a friendlier CLI, and you're most of the way to Nix's guarantees without needing to learn the Nix language itself, a reasonable middle path if the depth of Nix appeals but the syntax doesn't.

The honest scoping note for a solo project: a README with a bootstrap section, "run this, install that version, set these two env vars", is often genuinely enough. You don't owe a solo side project a devcontainer just because a devcontainer exists. The judgment call is the same one running through this whole guide: pick the cheapest version that actually solves the problem you have, and reach for more machinery only once the actual pain, a teammate joining, a second machine, a CI run that behaves differently than your laptop, shows up and asks for it.

Part 9, Working Inside Someone Else's Rules.

This is the rung the whole guide has been building toward, because it's the one where all the habits from Parts 1 through 8 either pay off or come due. Joining an org, or a project, or a client engagement, where direct prod SSH isn't a thing, where standing database credentials don't exist, and where an agent can't run unattended without someone signing off, is where the cutover actually happens. It's worth being specific about what "cutover" costs, because it's not abstract: it's the week where you're new, trying to make a good impression, and discovering in real time that half your daily reflexes have nowhere to land.

If your loop was built on scoped approvals and reversible steps, commit before experimenting, dry run before the real thing, allowlisted commands instead of blanket bypass, on demand credentials instead of a standing one in a, then the new org's guardrails slot into a shape your habits already occupied. You ask for a break glass credential the same way you were already asking Claude Code for a scoped approval. You request access through their bastion host the way you were already avoiding a standing SSH session into your own droplet. Nothing about the motion is new; only the specific tool asking the question changed.

If your loop was built on bypass instead, skip permissions as the default, instead of, a prod credential that just lived on your machine because it was easier, then you're not adopting the new org's process, you're building your entire working method from scratch, during onboarding, while trying to look like someone who already knows how to work this way. That's the actual cost the source teaching is naming. It's not a moral failing to have built the fast habits; it's just an expensive week you didn't have to have, and the whole argument of this guide is that the reversible version of each habit was available at the same speed the whole time.

The second half of this rung is a skill distinct from hygiene itself: what to do when you disagree with a control. Every real org has at least one rule that feels like it's slowing you down for no good reason, and the response that actually builds trust, as opposed to burning it, has a specific shape. Name the risk the control is protecting against, out loud, in your own words, so the other person can confirm you understand why it exists rather than just that it's annoying. Propose a cheaper alternative that addresses that same risk, if you have one, not "can we skip this" but "here's a lighter version that still covers the thing you're worried about." And if the answer is still no, accept it. That's the hard part, and it's the part that matters: quietly routing around a control you disagree with, using your old workaround because you know it works and nobody's watching this specific corner, destroys two things at once. It destroys the trust that you'll actually follow the rules you've agreed to, and it destroys the evidence that would have let someone notice the control was miscalibrated in the first place. A control that gets quietly bypassed looks, from the outside, like a control that's working fine, nobody sees the friction, so nobody ever fixes it. Disagreeing openly and losing the argument is a contribution. Disagreeing silently and working around it anyway erases the signal that would have eventually fixed the actual problem.

Part 10, Setting the Standard.

Eventually the habits in this guide stop being just yours to hold, and you find yourself in the position of designing what other engineers' fingers memorize instead of only your own, a lead role, a staff role, or just the person on a small team who ends up writing the everyone inherits. The governing rule at this altitude is uncomfortable but true: a control that people quietly route around is worse than no control at all, because it manufactures the appearance of safety while the actual behavior drifts somewhere else, unmonitored, precisely because everyone assumes the control is handling it.

The design goal that avoids this is making the safe path the fast path, structurally, not through willpower. On demand credentials that expire shortly after issue need to be more convenient to request than typing out a file by hand, if the safe version is slower, people will build the unsafe version regardless of what the policy document says, every time, because that's what habits under deadline pressure do. Allowlists need to cover the commands people are actually running day to day, not a theoretical ideal set, an allowlist that's too narrow just trains everyone to ask for bypass instead, which is the opposite of the intended effect. And these defaults belong in the repo template and the bootstrap script, not in a wiki page someone has to remember to read, a new project that's already wired up with the right lint config, the right agent permission scoping, and the right credential pattern from the moment it's created never has to unlearn anything, because it never learned the wrong thing to begin with.

The trap worth naming explicitly is becoming the process police, the person whose contribution to the team is mostly saying no. That role burns the exact trust this whole guide is built on, and it's also just not where the leverage is: most disagreements about a control aren't worth having, because most controls don't actually cost anything real. The discipline is ranking battles by irreversibility, same as Part 1's whole model, just applied to which fights you pick rather than which actions you take. Push hard on the controls that are actually load bearing, the ones protecting against something genuinely irreversible, and let the merely annoying ones go. Related to that: telling the team explicitly which controls are load bearing and which are preference is itself a service, because an engineer who doesn't know the difference will treat every rule with the same seriousness, which either means they treat trivial rules like emergencies or, more likely, and more dangerous, they start treating the serious ones like trivia too, because nothing distinguished them.

Last piece: break glass paths, the "in a genuine emergency, here's how you get direct access anyway" mechanism, should exist, should be documented, and should be logged, not forbidden outright. A team with no emergency path either freezes during a real incident or has everyone quietly building an undocumented one, which is worse than the documented version in every way that matters. The difference between a break glass path and a YOLO habit is exactly the difference this whole guide has been drawing: one is rare, visible, and accounted for; the other is the thing your fingers do by default because nobody ever built the visible version.

The Ten Habits, Ranked by Cost to Adopt Versus Cost to Retrofit.

This is the part to act on today. Ranked from cheapest to adopt right now to most context dependent, with the honest note on which end of the cost curve each one sits.
Commit before experimenting, even solo. Costs one command. Retrofitting it after a bad session costs whatever the bad session cost. There's no version of this that isn't worth doing immediately.
SELECT before DELETE, LIMIT before trusting a predicate. Costs the time to read a row count. Retrofitting it after the wrong rows are gone costs a restore, if you have one, or costs the data if you don't.
Use by reflex, not. Costs nothing, same keystrokes. Retrofitting the habit after you've clobbered someone's push costs an apology and a recovery, and sometimes their commit doesn't come back.
Scope production credentials to expire, don't let them sit on your machine. Costs a small amount of setup once. Retrofitting it after a leak costs an incident review and every credential you have to assume is now compromised.
Allowlist agent commands instead of reaching for bypass. Costs ten minutes to set up an allow/deny list once per project type. Retrofitting it means unlearning a reflex that's been reinforced every single session since you started using the tool.
Verify with evidence, not a summary. Costs the one extra step of actually reading the output. Retrofitting it costs the reputation hit of the first time someone finds out "verified" meant "assumed."
Separate keys and terminal contexts for local versus droplet work. Costs setting it up once. Retrofitting it costs the moment you almost typed the wrong command in the wrong window, which you won't always catch.
Pin your lockfile, your tool versions, and your project config in the repo. Costs nothing beyond committing files you were probably going to commit anyway. Retrofitting it costs a "works on my machine" debugging session at the worst possible time, usually right when someone new is trying to get started.
Layer at least one secret scanner, even solo. Costs a pre commit hook. Retrofitting it costs discovering a credential in git history months after it leaked, with no idea how long it's been exposed.
Know which controls are load bearing before you're asked to follow someone else's. This one's the most contextual, it only really firms up once you've seen a few real controls up close. But the earlier you start asking "what risk is this actually protecting against" instead of just complying or resisting, the less of a cutover the eventual transition costs you.

Nothing on this list asks you to be slower today. Every item is either free at your current speed or close to it. The only thing being bought is the version of fast that still works after the rules change, and the rules changing isn't a hypothetical, it's just a later Tuesday.

See also: for the full rule catalogue this guide deliberately didn't re teach, for the human approval path to production that this guide only touched at the edges, and for the companion discipline of reviewing what an agent actually produced rather than how it was allowed to produce it.


Part 5. Hygiene Is An Economic Argument.

Hygiene Is an Economic Argument, Not a Moral One.
A habit built on a bypass flag is a loan against your future self. A habit built on scoped approval is paid in full today, at the same speed.

Tier: Beginner
Lesson handle: L01 hygiene is an economic argument

TL;DR.

Every dev tooling shortcut you take today either transfers for free into your next job/scale/org, or has to be
unlearned under pressure the day someone else's policy shows up. That's the whole model. It has nothing to do with
being careful, responsible, or grown up, it's a cost comparison between "pay a little now" and "pay a lot later,
at the worst possible time." This lesson names the axis that actually predicts which bucket a habit falls into
(reversible vs. irreversible, not "how it feels"), and gives you the short list of habits this guide will spend
real words defending. Everything else is contextual, and we'll say so.

Intuition.

Picture two versions of you, both shipping a feature to the droplet on a Tuesday night, both moving at identical
speed.

Version A runs Claude Code with, SSHes straight into the box, and has the prod
database password sitting in a file that's been open in a terminal tab for three weeks. Version B runs
Claude Code with a scoped allowlist (, a few more), deploys through a script that
pulls prod credentials on demand instead of storing them, and treats as something to type out
in full with instead of muscle memory.

Tonight, these two workflows feel the same. Same number of keystrokes, same time to ship, same result. The
difference is invisible until one specific event happens: Version A joins an org, or crosses a scale threshold,
where the bypass is no longer available. Direct prod SSH gets revoked. The agent gets sandboxed by policy. The
habit gets caught by a secret scanner in week one. At that moment, Version A isn't just missing a
convenience, they're missing the reflexes their fingers spent months building, and they have to rebuild the
whole workflow while a new team is watching and a deadline is running.

Version B's habits don't change at all. The allowlist gets a few more entries. The on demand credential fetch
already looked like whatever the new org's tooling expects. Nothing to unlearn, because nothing was ever borrowed
against the future.

That gap, the cost of unlearning a reflex under pressure, versus the cost of never having needed to learn it
that way, is the entire argument of this guide. It is not about danger in the moment. Plenty of "risky looking"
things are actually fine (see below). It's about what happens at the cutover.

Same speed today, wildly different bill at the cutover, that's the whole argument.

What's actually happening.

Two things are easy to conflate and this lesson exists to pull them apart:

Axis 1, reversibility. Can this action be undone, and at what cost, if it turns out to be wrong? A git
commitDELETESELECT against the
same WHERE clause is not. This axis predicts real damage.

Axis 2, how careful it feels. Typing out a long flag, reading a scary looking prompt, feeling the friction
of a permission dialog. This axis predicts nothing about damage. It only predicts how virtuous you feel in the
moment, and virtue is not the currency this guide trades in.

The mistake most hygiene advice makes is optimizing axis 2, "slow down," "double check," "be more careful", as
if friction itself were the goal. That advice is expensive (it costs you real speed) and doesn't even buy you the
thing you wanted (protection from irreversible mistakes), because plenty of low friction actions are perfectly
reversible and plenty of ceremony laden ones aren't.

This guide optimizes axis 1 instead. The question for any given tool affordance is never "does this feel
dangerous", it's "if this is wrong, what does undoing it cost, and does my current workflow make that cost
cheap or expensive?" A bypassed permission prompt on a is fine, worst case you it.
A bypassed permission prompt on against a directory you didn't fully specify is not, because there may be
nothing to undo.

Once you're sorting by reversibility instead of by vibes, the "YOLO" affordances this guide is actually worried
about turn out to be a short, specific list, not "everything fast," not "everything unattended." Speed is fine.
Unrecoverable speed is the only thing that earns ceremony.

The workflow (copy this).

You don't need a new daily ritual for this lesson, it's the lens the rest of the guide applies. But here's the
one question gut check, usable in the two seconds before you type a command or approve an agent action:
Name what could go wrong. Not "something bad", the actual failure. ("The agent runs a migration against
the wrong database.")
Ask: if that happens, what do I do next, and how long does it take? Seconds (revert a file,
on an unpublished commit) becomes proceed at full speed, no ceremony needed. Hours or "call someone and hope" (prod
data gone, a credential now lives in a public repo's history) becomes that's where the extra keystroke, the scoped
flag, the dry run earns its cost.
If it's the expensive bucket, ask whether today's shortcut is load bearing or throwaway. A with a
throwaway Stripe test key costing nothing to rotate is not the same problem as a with the one prod
credential you'd have to explain losing.

That's it. This isn't a checklist to run every time, it's the filter that tells you which of the later lessons'
habits are worth building into reflex versus which are fine to skip on a given solo prototype.

The cheap substitute.

This lesson doesn't introduce specific risky affordances yet (that's L02's job), but it does set the shape every
later lesson will follow, so it's worth stating once here: the fix for a YOLO habit is almost never "do it more
slowly." It's "answer a narrower question instead of a blanket one, at the same or nearly the same speed."
Bypassing all permission checks answers "let the agent do anything", the cheap substitute is answering "let the
agent do these categories of thing" once, via an allowlist, and then moving at full bypass equivalent speed
inside that boundary (covered fully in L05).
Storing a standing prod credential answers "let this machine always be able to reach prod", the cheap
substitute is a credential fetched on demand for the one operation that needs it (L04).
answers "overwrite whatever's there", answers "overwrite it, but only
if it's still what I last saw" (L06).

None of these substitutes cost meaningfully more time than the blanket version. That's the property that makes
this an economic argument rather than a discipline argument: if the safe version were slower, this guide would
have to justify a tradeoff. It mostly doesn't have to, because the safe version is usually a few keystrokes of
setup, one time, and then free forever.

Produce the artifact.

The artifact for this lesson is a short list, pin it wherever you keep guide notes, because the rest of the guide
is organized around it. Write down:

The point of writing it down isn't ceremony, it's making explicit, once, which habits you're deciding to make
load bearing muscle memory versus which ones you're consciously choosing to skip on a given project. Both are
legitimate choices. What's not legitimate is not noticing you made one.

What this costs you.

Honest accounting, because this guide loses credibility the moment it pretends hygiene is free:
Scoped permission allowlists cost you a few minutes of setup per project and occasional friction the first
time you hit a command that isn't on the list yet. After that, they're free, often faster than a bypass
workflow, because you stop getting surprised by an agent doing something you'd have blocked anyway.
On demand credentials cost you an actual script or process you have to build once (a fetch step, a
short lived token) instead of just pasting a value into. This is the one habit on the list with real
up front cost, and it's legitimately not worth it for a solo prototype nobody else touches and that has no real
data behind it yet.
and reflog aware git habits cost nothing. Same keystrokes, same speed, strictly more
information.
Reproducibility tooling (Nix, devbox, mise, devcontainers) costs real setup time and is genuinely not worth
it solo, early, on a single machine you control. It starts paying for itself the moment a second person or a
second machine touches the project.

The tradeoff is not worth paying when: the project is a solo prototype, the data behind it is fake or worthless,
and you're the only one who will ever run it. It becomes worth paying the moment any of those three stop being
true, a second contributor, a second environment, or real data/credentials entering the picture.

Pitfalls.
Treating "feels risky" as the signal. A long, scary looking flag you type once is not automatically worse
than a short quiet one you type constantly. Judge by what happens if it's wrong, not by how it reads on screen.
Applying universal rigor to contextual decisions. Not every project needs Nix flakes. Forcing hygiene onto a
throwaway prototype is its own kind of waste, it's just waste in the other direction from YOLO.
Confusing "I built the habit" with "I document why." The artifact above is worth revisiting when a project's
stakes change (a prototype gets a real user, a side project gets a co founder), the contextual list isn't a
one time decision.
Assuming the cutover is hypothetical. If you're reading this guide at all, some version of the cutover is
plausible for you: a new job, a client with their own infra rules, a project that outgrows solo status. The
question isn't whether it happens, it's whether your fingers are ready when it does.

Common misconception.
"Hygiene means being more careful, which means being slower."

No, most of the habits this guide defends cost the same number of keystrokes as the shortcut they replace. The
ones that do cost real time (on demand credentials, reproducibility tooling) are flagged as contextual precisely
because they cost real time, and you get to decide per project whether that cost is worth paying yet. This guide
never asks you to pay for ceremony that doesn't buy you anything.
"If I'm working solo, none of this matters, there's no one to protect against but myself."

The protection was never about a teammate. It's about not building reflexes that have to be surgically removed the
day a teammate, a client, or a new employer's policy shows up. Solo ness changes which habits are worth building
now (see the contextual list), not whether the cutover model applies at all.

Check yourself.
What's the actual axis this lesson says predicts damage, and what's the axis that predicts nothing?
Reversibility predicts damage: can the action be undone, and at what cost. How careful or ceremonious an action
feels predicts nothing about damage, it only predicts how virtuous you feel doing it.
Two engineers ship at identical speed tonight, one via bypass, one via scoped habits. Where does the cost of the bypass approach actually show up?
Not tonight, it shows up at the cutover event (new org, new policy, new scale threshold) when the bypass stops
being available and the reflexes built on it have to be unlearned under deadline pressure, in front of new people.
Name the four habits this lesson calls universal.
Scoped agent permissions over blanket bypass; on demand prod credentials over standing ones; force with lease
and reflog aware git habits over plain force; verifying actual output over trusting a confident summary.
Give an example of an action that feels risky but is actually cheap to undo, and one that feels routine but is actually expensive to undo.
Feels risky, cheap to undo: approving an agent to run for a new dependency, worst case,
it. Feels routine, expensive to undo: running a DELETE without first running the equivalent
SELECT to confirm the row count, if the WHERE clause is wrong, the data is just gone.
Under what conditions does this lesson say the tradeoff of hygiene tooling (e.g. on demand credentials, reproducible environments) is genuinely not worth paying?
Solo prototype, worthless/fake data behind it, and no one else will ever run it. The tradeoff flips the moment
any of those three stop being true, a second contributor, a second machine, or real data/credentials.
Why does this guide reject "just be more careful" as its core advice?
Because it optimizes the wrong axis (how careful something feels) instead of the one that predicts real damage
(reversibility), and it costs real speed without reliably buying protection, some low friction actions are
perfectly safe, some ceremony laden ones aren't.

Terms used.

See./dictionary.md for definitions of: reversibility, load bearing habit, cutover cost,
scoped approval, blast radius.

Going deeper.
L02, The YOLO Catalogue, the specific affordances this lesson's model applies to
L05, Agentic Workflow Hygiene, the full permission mode range and allowlisting mechanics
L09, Working Inside Someone Else's Rules, the cutover this lesson previews, in full././production access discipline/ index.md, the human path to prod side of this, at org scale././occupational hazards/ index.md, the broader rule catalogue this guide's habits sit inside


Part 6. The Yolo Catalogue.

The YOLO Catalogue.
Every skip the check flag turns a question your tools would otherwise ask you, "are you sure?", into a
standing "yes." Fingers memorize standing answers. This lesson lists the common ones, what they actually
cost you, and a substitute that answers the same real question for the same number of keystrokes.

Tier: Novice
Lesson handle: dev tooling hygiene/L02 the yolo catalogue

TL;DR.

There's a family of affordances across your whole toolchain that all do the same thing: replace a narrow,
answerable question ("does this specific push clobber someone?" / "is this specific package what it claims
to be?") with a blanket "don't ask, just do it." They feel identical to use, same keystroke count, same
speed, but one is a scoped answer to a scoped question and the other is a standing override that fires on
everything, including the one case where the question mattered. This lesson walks the catalogue: agent
bypass flags, /, disabled TLS verification, reflexive sudo, on
destructive CLIs, silenced type/lint errors, and curl pipe to shell installs. For each: why it feels
reasonable, the specific failure it enables, and a substitute that costs the same effort right now.

Intuition.

Picture two ways to get through a security checkpoint every day. One: you show your badge each time: takes
two seconds, and if your badge is ever revoked or someone tailgates behind you, the checkpoint still does
its job. Two: you prop the door open with a wedge because typing the badge code is mildly annoying. Both get
you through equally fast. But the wedge doesn't know the difference between you and anyone else, and the day
someone finally notices the propped door, it's not a two second fix, it's a full audit of who walked through
while it was open.

Skip flags are the wedge. They're not slower to avoid, is the same number of
keystrokes as. The cost isn't paid in typing, it's paid in what the habit does to your
fingers: after the hundredth use, your hands produce or as a
reflex, not a decision, and reflexes fire in the one case where you needed the decision.

What's actually happening.

Every entry in this catalogue follows the same shape:

A scoped answer resolves one situation. A blanket override resolves every situation the same way, including the bad one.

Below, each affordance: why it feels reasonable, what it actually enables, and the substitute.
Agent permission bypass ( / bypass mode).

Why it feels reasonable: you're iterating fast in an agentic workflow, every prompt is "yes, obviously,"
and clicking through them feels like the tool doesn't trust you.

What it enables: the agent can write to protected paths, run any command, and act on anything it read
from a file or a webpage, including content designed to manipulate it, with nothing standing between
"the agent decided" and "it happened." Anthropic's own docs restrict this mode to isolated containers/VMs
without internet access, which is a strong signal about what it's actually for.

Substitute: acceptEdits mode for routine file work, or classifier mediated Auto mode when eligible,
paired with a per project permissions.allow list for the commands you actually run
(, etc.) and explicit ask rules on the ones you want a beat before. Same speed once the allowlist is warm, you stop seeing prompts for the 20 commands
you run 200 times a day, and you still see them for the one command you run twice a year.
Why it feels reasonable: you rebased, squashed, or amended, and the remote just needs to catch up to
what you know is right.

What it enables: if the remote ref moved since you last looked, someone else pushed, or a CI job
committed, overwrites it with no check, silently discarding those commits.

Substitute, which refuses if the remote moved since your last fetch. Same
command shape, one word longer. Honest caveat worth knowing: running immediately before the push
updates what "since your last fetch" means and can quietly defeat the protection, so the habit is
force with lease without a fetch sandwiched in front of it, not force with lease as a magic word.
/.

Why it feels reasonable: the hook is slow, or it's failing on something unrelated to your change, and
you just want this one commit through.

What it enables: whatever the hook checks, lint, secret scanning, type check, doesn't run, and nothing
records that it didn't. Do it enough times and you can't tell "hooks have been passing" from "hooks have been
skipped."

Substitute: fix the hook or scope it, don't disable the check. If it's genuinely one broken unrelated
check on one commit, that's a you can defend after the fact, the difference between that and
a habit is whether you could say out loud, right now, why this one time.
Disabled TLS verification (, ).

Why it feels reasonable: a self signed cert or a local dev proxy is throwing a cert error and you just
want the request to go through so you can keep debugging.

What it enables: the whole point of TLS verification is confirming you're talking to the host you think
you're talking to. Turn it off and a request to your droplet and a request to something impersonating your
droplet look identical to the tool. This is the one entry in the catalogue where the failure mode isn't
"rare bad day," it's "silently always exploitable for as long as the flag is set," which is why it's worse
than it looks even when nothing bad happens for months.

Substitute: trust the specific cert, or fix the cert chain, or scope
the disable to a throwaway local only script that never touches a real host. Never let it live in a shell
profile, an env var that's always set, or a script that also runs against anything real.
Reflexive sudo.

Why it feels reasonable: half of everything wants root, and typing sudo in front of every command that
fails without it is faster than figuring out why it needed root in the first place.

What it enables: a typo'd command now runs with full system authority instead of failing harmlessly.
and are one stray space apart, and only one of those is
recoverable without root.

Substitute: run as your normal user by default; reach for sudo for the one command that needs it, not
as a prefix you reapply to the whole session. If you're running the same privileged command repeatedly,
that's a visudo entry scoped to that one command, not a habit of prefixing everything.
/ on destructive CLIs.

Why it feels reasonable: you're scripting something and don't want to babysit an interactive prompt, or
you've answered "yes" to this exact prompt fifty times already.

What it enables: the prompt was there because the tool's author decided this specific action deserved a
pause, a bulk delete, an irreversible migration, a package install that runs a postinstall script.
removes the pause for every future invocation of that command, including the one where the arguments are
wrong.

Substitute: is fine in a script that only ever runs against a fixed, reviewed set of inputs (CI, a
Makefile target you wrote and control). It's the interactive and reflexive use that's the problem, typing
by hand because the prompt is annoying you today. If you're doing that, the fix is reading the prompt
once, not suppressing it forever.
Silenced type/lint errors (, overrides).

Why it feels reasonable: the checker is wrong about this one line, or you'll come back and fix it
properly later, and right now it's blocking you from running anything.

What it enables: the suppression comment doesn't expire. "Later" rarely comes, and each one silently
narrows how much you can trust "the linter is clean" as a signal, eventually it stops meaning anything
because half the file is opted out.

Substitute: scope the suppression to the exact line with a comment saying why (// @ts ignore: upstream
type is wrong until vX, see issue number 123), not a directive wide or file wide disable. A suppression with a
reason attached is a decision you can revisit; a bare one is a permanent hole.
(curl pipe to shell installs).

Why it feels reasonable: it's the one liner the project's README gives you, and typing it out is the
fastest way to get the tool installed.

What it enables: you're executing whatever that URL serves, right now, with your user's full authority,
sight unseen, and what it serves can change between when the README was written and when you run it, or
depend on a redirect you didn't check.

Substitute: download the script first, read it, then run it, or better,
pin to a released version and verify a checksum/signature if the project publishes one. Costs one extra
command the first time; costs nothing on repeat installs once you know the script is stable.

The workflow (copy this).

A concrete decision sequence for any "there's a skip flag available" moment:

The cheap substitute.

Produce the artifact.

Two small artifacts that make several of these substitutes the default instead of something you have to
remember each time.

A project level Claude Code allowlist  covering the commands you actually run day
to day, so acceptEdits mode stops feeling slower than bypass:

A git alias that makes the safe force the shorter thing to type than the dangerous one, so the reflex
points the right way:

What this costs you.

Honestly: almost nothing, most of the time. over costs nothing. A warm
allowlist costs nothing after the first session of building it. Reading a curl'd install script before
running it costs maybe thirty seconds, once, and you likely won't reread it on the next of
the same tool.

The one place this guide will admit a real tradeoff: bypass mode agent runs are materially faster when
you're doing rapid, disposable, low stakes exploration, a scratch script in a repo with nothing valuable in
it, a container you'll throw away. That's a legitimate use of the wedge in the door, on a door that doesn't
lead anywhere. The failure mode isn't using bypass mode once; it's using it as the default daily driver
setting, so it's what your hands produce without thinking when you cd into a repo that does matter.

Pitfalls.
Treating "I do this carefully" as a substitute for the scoped mechanism. Care doesn't scale across a bad
day, a rushed afternoon, or session 400; a scoped allow rule does.
Fetching right before, this quietly re establishes "what the remote looks
like" and can defeat the exact protection you were reaching for.
Suppressing a lint/type error file wide when the actual problem is one line, the blanket version is the
same number of keystrokes as the scoped one, so there's no speed reason to reach for it.
Assuming a flag named for convenience ("skip," "force," "yes," "no verify") is scoped by nature. None of
them are, the name describes the shortcut, not the blast radius.

Common misconception.
"I only use / bypass mode / sudo when I know it's safe."
The problem was never the times you knew. It's that the flag doesn't know, and it fires exactly the same way
on the day you're wrong, tired, or the thing you're looking at is subtly not what you think it is. The scoped
substitute isn't there because you're careless, it's there because it does the safety check for you on the
one day your own judgment is the thing that's off.
"Skip flags are how experienced engineers move fast."
Experienced engineers who move fast mostly aren't skipping checks, they're using tools whose checks are
cheap and specific enough that skipping never felt worth it in the first place. Speed came from good
defaults, not from disabled ones.

Check yourself.

What's the actual difference between force and force with lease, and what still defeats the latter?

refuses to push if the remote ref moved since your last fetch; plain pushes
regardless. Running immediately before the push updates your view of the remote and can silently
defeat the protection, so the habit is force with lease without a fetch sandwiched in right before it.

Why is disabled TLS verification worse than most other entries in this catalogue, even though it "feels" like a minor debugging convenience?

Most skip flags create risk only on a rare bad day (a stray typo with sudo, a remote that happens to have
moved). Disabled TLS verification removes the host identity check entirely, for every request, for as long
as it's set, so the exposure isn't a rare event, it's continuous and silent for however long the setting
lives, whether or not anything exploits it.

Is y on a destructive CLI always a bad habit?

No, it's fine, even good, in a script you wrote that runs against a fixed, reviewed set of inputs (CI, a
Makefile target). The risky version is typing by hand, interactively, because the prompt is annoying, that's the case where the flag removes a check on an action whose arguments haven't been double checked.

What makes a scoped @ts ignore different from a bare one, and why does that difference matter later?

A scoped suppression names the exact line and states why ("upstream type is wrong until vX, see issue
number 123"), which makes it a decision you can revisit and eventually remove. A bare one is indistinguishable from
"I didn't understand this" and tends to become permanent, and enough of them make "the linter is clean" stop
meaning anything.

Why does this lesson call bypass permissions mode legitimate for some disposable work, rather than telling you never to use it?

Because the risk it removes (an agent taking an unreviewed action) only matters when the action can touch
something you can't easily recover, a scratch script in a throwaway repo or container has no such blast
radius. The failure mode isn't the occasional legitimate use; it's letting it become the default reflex you
reach for in repos that do matter.

Why is a warm Claude Code allowlist not actually slower than bypass mode day to day?

Once the allow/ask rules cover the commands you actually run, routine work, status checks, test runs,
edits, proceeds without prompting, same as bypass. The only place you still see a prompt is on the commands
you scoped as worth a pause, which is exactly the point: the slowdown is concentrated on the few actions
where a beat is worth having, not spread across everything.

Terms used.

See./dictionary.md for: protected paths, classifier mediated Auto mode, permissions.allow/deny/ask, reflog, push protection.

Going deeper.
L01 hygiene is an economic argument.md, the cutover cost model this catalogue is built on.
L05 agentic workflow hygiene.md, the full permission mode range and allowlisting mechanics in depth.
L06 reversibility at the keyboard.md, why reversible mistakes are cheap regardless of which flag caused them.
L04 credential hygiene at the keyboard.md, where the credentials these flags expose actually accumulate./git workflow/ index.md, broader git practice beyond the force/no verify pair covered here./secrets management/ index.md, deeper treatment of secret scanning and credential handling.


Part 7. Your Machine Is An Environment.

Your Machine Is an Environment.
Your laptop already has installed software, running daemons, network reach, and standing credentials. The only thing it's missing, compared to a "real" environment, is change control and monitoring, which means when it's wrong, nobody notices until the damage is done.

Tier: Novice
Lesson handle: dev tooling hygiene/L03 your machine is an environment

TL;DR.

You already think in terms of "environments", dev, staging, prod, the droplet. Each one has a boundary, a purpose, and (ideally) a blast radius you can reason about. Your laptop is also an environment. It runs services, holds keys, and, thanks to Tailscale and Cloudflare tunnels, can reach production as easily as your terminal can reach localhost. The difference is that nobody wrote a runbook for it, nothing audits changes to it, and no one gets paged when it does something wrong. That's not a reason to lock it down like a bank vault. It's a reason to ask one specific question about it: if this machine did something stupid right now, a bad rm, a leaked key, a runaway script, what's the actual radius of the damage? Shrinking that radius is mostly free. You do it once, not every day.

Intuition.

Think about how you already reason about the droplet. You know what's running on it (Caddy, the tunnel, whatever services), you know what it can reach (the internet, other boxes on the Tailscale net), and you know what happens if it gets compromised or you fat finger a command on it, because you've thought about that, at least a little, since it's "production."

Now apply the same lens to the machine you're typing on right now. It has:
Installed software, Node, pnpm, Claude Code, browsers with saved sessions, whatever CLIs you 'd eighteen months ago and forgot about.
Running daemons, Docker Desktop, background sync tools, the Cloudflare tunnel client if you run one locally, maybe a local dev server still bound from yesterday.
Network reach, not just "the internet." Tailscale puts this machine on the same private network as your droplet. A tunnel puts a public hostname in front of something running here. Reach isn't bounded by "am I on the same LAN" anymore; it's bounded by which auth tokens and configs happen to be sitting in, and your shell history.
Standing credentials, SSH keys, API tokens, maybe a database connection string you pasted into a file eight months ago and never rotated.

The laptop is a superset of "an environment with no change control." Every other environment you touch got that way because someone decided it needed guardrails. Your laptop never got that conversation, it just accumulated capability, silently, one and one saved SSH key at a time.

This isn't an argument for treating your laptop like a hardened prod box. It's an argument for asking a cheaper, sharper question than "is my laptop secure":

"Secure" is a mood. "Blast radius" is a number you can actually reduce.

What's actually happening.

The reason this matters now, specifically for you, is that your setup already collapses the distance between "my laptop" and "my production infrastructure":
Tailscale puts this machine on the same private mesh as the droplet. If your laptop is compromised or an agent runs something unintended, the network boundary that used to protect the droplet from "random machines on the internet" doesn't apply, this machine is already inside.
Cloudflare tunnels mean things running on this laptop can be reachable from the public internet without you ever opening a router port. That's fantastic for iterating fast. It also means "local" stopped being a synonym for "isolated" a while ago.
The droplet itself is one ssh command away, and if that command doesn't need a password prompt or a hardware key touch, the distance between "I am editing a file on my laptop" and "I am typing directly into production" is exactly the width of a terminal tab switch.

None of this is a mistake, it's the setup that lets you move fast solo, and it's the right setup for that. The point isn't "undo Tailscale" or "stop using tunnels." The point is: because reach is this wide, the local box is no longer a small blast radius by default. It has to be made small on purpose, in a couple of cheap places, or it's carrying prod adjacent risk without anyone (including you) having decided that on purpose.

The workflow (copy this).

You're not building a security program. You're doing a once per setup pass, then a light habit that costs seconds per day.

Once, when you set up or revisit a machine:
Inventory what can reach what. Open your SSH config  and your cloud CLI configs (, or wherever your droplet/DO tokens live) and just look. Which keys let this machine into production without a second factor? Which ones are scoped to a single droplet vs. an account wide token?
Separate keys by blast radius, not by project. One SSH key for "read only / low stakes" boxes, a different one for anything that can touch prod data or billing. This costs you one extra and one IdentityFile line per host in, not a new workflow.
Give risky work its own terminal profile. A distinct terminal profile (different shell config, different color, whatever makes it visually obvious) for sessions where you intend to touch the droplet or run an agent with elevated permissions, versus your everyday coding profile. The point isn't ceremony, it's that your fingers and eyes get a signal: this window is different before you paste something you'd regret pasting into the wrong tab.
Make sure backups aren't something this machine can delete. If your only backup of something that matters lives in a folder this same laptop can, it isn't a backup, it's a second copy of the same single point of failure. Push it somewhere this machine only has append or read access to (a git remote, an S3 bucket with versioning, the droplet itself if the laptop's credentials to it are read only).

Ongoing, per session (seconds, not minutes):
Before you fire off an agentic Claude Code session with broad permissions, glance at which terminal profile / directory you're in. Is this the "can reach prod" tab or the "just editing" tab?
When you're about to run something with real reach (deploy, migrate, touch the droplet), ask the blast radius question once: if this command or this agent goes sideways right now, what does it take out? If the honest answer is "nothing that isn't already backed up or reversible," proceed at full speed, that's the whole point of doing steps 1 4 up front.

The cheap substitute.

The throughline: none of these substitutes slow down your actual work. They're setup time decisions, not per commit ceremony.

Produce the artifact.

A short, living checklist, put it wherever you keep personal notes (or as a comment at the top of your ). This is the actual deliverable of this lesson: a 5 line personal standard, not a policy document.

And a concrete one time check you can run right now to see what's actually reachable:

Run those two, look at the output honestly, and you have a real answer to "what's my blast radius right now" instead of a guess.

What this costs you.

Setting up a second SSH key and a distinct terminal profile costs you maybe fifteen minutes, once. Checking occasionally costs you ten seconds when you remember to do it. None of this adds a step to your daily loop, you're not adding a confirmation dialog to every git push, you're front loading a couple of structural decisions so that the fast path stays fast and narrow.

Where this is genuinely not worth it: a disposable prototype repo you'll delete in a week, running entirely local with no tunnel and no droplet connection. There's no blast radius to shrink because there's no reach to begin with. The habit is worth building on your daily driver machine and your droplet adjacent workflows, not on every throwaway experiment.

Pitfalls.
Treating this as "harden the laptop like a server." You're not installing a firewall appliance or disabling your own admin rights. The target is a short list of separations, not a lockdown.
Confusing "many keys" with "safe." A second SSH key that lives in the same unencrypted folder, gets loaded into the same, and gets used from the same terminal profile as everything else buys you almost nothing. The separation has to actually change what a single mistake can reach.
Forgetting that agent sessions inherit your blast radius. An agentic Claude Code session running in a directory with prod reaching SSH keys and a Tailscale connected network stack has exactly the reach you have, at agent speed. This is the direct link to how you scope agent permissions, see the agentic workflow lesson below, but the underlying fact is a machine fact, not an agent permissions fact: the agent can only reach what the machine can reach.
Doing the inventory once and never again. Every new tunnel, every new global CLI install, every new SSH key you generate for a new service is a small addition to blast radius. It doesn't need a ceremony each time, just don't let six months pass without a two minute glance at what's listening and what keys exist.

Common misconception.
"My laptop is behind my home network / it's not exposed to the internet, so it doesn't need this kind of thinking."

Tailscale and Cloudflare tunnels exist specifically to make that sentence false on purpose, because it's useful to make it false. That's not a criticism of using them, it's the reason the "is my laptop secure" framing (which implicitly means "is it exposed to randoms on the internet") stopped being the right question. The right question is about reach you deliberately created, not reach an attacker has to find.
"If I keep everything on one machine I trust, I don't need separate keys or profiles, I'm the only one using it."

Trusting yourself isn't the risk being managed here. The risk is a single mistake (a bad command, a compromised dependency, a misfired agent action, a script you copy pasted from somewhere) having the widest possible reach because nothing narrowed it in advance. Separation protects you from yourself on a bad day, not from a hypothetical other user.

Check yourself.
What's the actual difference between your laptop and "an environment," in the sense the term is used for dev/staging/prod?
Nothing structural, it has software, daemons, network reach, and credentials just like they do. The difference is that dev/staging/prod typically have change control and monitoring around them, and your laptop doesn't. It's an environment that nobody is watching.
Why doesn't "is my laptop on my home network" answer the reach question anymore?
Because Tailscale puts it on the same private mesh as your droplet, and Cloudflare tunnels can expose something running on it to the public internet without any router configuration. Local network boundaries stopped being the boundary that matters once you deliberately punched holes through them for convenience.
Give one example of a "cheap now, expensive later" habit from this lesson, and say why it's cheap now specifically.
A separate SSH key for prod adjacent hosts. It's cheap now because it's one and one config block, no change to your daily workflow. It's expensive to retrofit later because by then you have to audit every place the shared key is loaded and rotate it under whatever pressure caused you to notice the problem.
Why is a second SSH key that lives in the same ssh agent, used from the same terminal profile, not actually a meaningful separation?
Because the separation needs to change what a single mistake or compromise can reach. If both keys are loaded into the same agent and used interchangeably from the same context, a mistake in that context still has full reach, the second key is decorative, not a boundary.
An agentic Claude Code session is running in a directory on your laptop with broad permissions. What determines its actual blast radius?
The machine's blast radius, not the agent's. The agent can only reach what the laptop it's running on can reach, the same SSH keys, the same Tailscale network membership, the same tunnels. Scoping the agent's permissions matters, but it operates inside whatever ceiling the machine itself sets.
When is it not worth doing this checklist for a project?
When the project has no real reach, a disposable local prototype with no droplet connection, no tunnel, no prod adjacent credentials. There's no blast radius to shrink because nothing extends beyond the machine. The habit earns its keep on your daily driver setup and anything touching the droplet, not on every throwaway experiment.

Terms used.

See./dictionary.md for: blast radius, tunnel, mesh network, credential scope, terminal profile.

Going deeper./L02 the yolo catalogue.md, the specific skip the check affordances (agent bypass flags, disabled TLS, sudo) that widen this same blast radius one keystroke at a time./L04 credential hygiene at the keyboard.md, where credentials specifically accumulate on this machine and how to keep the accident case boring./L05 agentic workflow hygiene.md, once you've narrowed what the machine can reach, this is how you narrow what an agent running on it is allowed to do with that reach././production access discipline/ index.md, the human side counterpart: how you're allowed to reach production, independent of what your machine is technically capable of././secrets management/ index.md, the deeper treatment of credential storage and rotation, beyond the "don't let one machine hold the skeleton key" framing here.


Part 8. Credential Hygiene At The Keyboard.

Credential Hygiene at the Keyboard.
Credentials don't leak from one dramatic mistake, they leak from a dozen boring places on your machine that never got a policy.

Tier: Intermediate
Lesson handle: L04 credential hygiene at the keyboard

TL;DR.

Credentials on a dev machine don't live in one place you can lock down once, they accumulate in shell history, files, cloud CLI config dirs, editor state, browser session stores, CI logs, and now agent transcripts. You cannot inspect all of those before every commit, and you shouldn't try. Two habits do almost all the work instead: default every project's ambient credentials to something non production, so the boring accident (a leaked key, a committed, an agent reading a config file it shouldn't) costs you nothing; and make the one credential that actually matters, production, something you cannot casually possess, so there's nothing sensitive sitting around to leak in the first place. Layer scanning on top as a backstop, not as the plan.

Intuition.

Ask "where are my secrets?" and you'll get a satisfying, wrong answer: "in my file, which is gitignored." That's true and it's maybe 10% of the surface. The rest is places nobody designed to hold secrets but that accumulate them anyway, because every tool that ever touched a credential leaves a trace somewhere:
Your shell echoes the command you ran, and if that command had inline, it's now sitting in or in plaintext, forever, unrelated to git.
A cloud CLI you authenticated once  wrote a token to or that outlives the terminal session where you typed it.
Your editor's workspace state, extensions, and language server caches sometimes persist environment variables or connection strings you pasted in to test something.
Your browser's cookie store holds live session tokens for every admin panel, dashboard, and SaaS console you're logged into, and browser profiles get zipped up, synced, and backed up without anyone thinking of them as a credential store.
CI logs echo environment variables constantly, especially in debug output, and CI log retention is usually "forever, searchable" by default.
And now, agent transcripts. If you asked Claude Code to debug a connection issue and it read your or shelled out env, the value is in the transcript too, a new artifact type nobody's mental model of "secrets" includes yet.

The reason this matters more than it used to: an agent moving through your filesystem at machine speed is more likely to stumble into one of these locations than you are by hand, simply because it reads more files per session than you do. Anthropic's own Claude Code auto mode (2026) explicitly flags reading SSH keys, cloud credential directories, browser profiles, shell history, and session transcripts as a recognized risk category subject to blocking rules, which is useful independent confirmation that this is a live surface, not a hypothetical one.

The fix isn't "audit all these locations before every commit", that doesn't scale and you'll stop doing it within a week. The fix is making the credentials that live in those locations boring by default, so an accidental leak from any of them is a shrug, not an incident.

What's actually happening.

Two separate problems get conflated under "secrets management," and they need different solutions:

Problem 1: ambient leakage. Credentials end up in places you didn't intend, through totally ordinary tool use, a pasted key in a debugging session, a CLI auth token cached on disk, a that got committed because didn't exist yet when the repo was young. This is inevitable at some rate. You cannot get it to zero. You can only control what it costs when it happens.

Problem 2: standing possession of high value credentials. A production database password, a live payment processor key, a prod admin token, sitting in a file on your laptop, valid indefinitely, usable by anything that can read that file (including, now, an agent you gave broad tool access to). This is the one worth real design effort, because the blast radius if it leaks is not "rotate a staging key," it's "someone has prod."

The same accident, seven different sources, the outcome depends entirely on which credential was sitting there, not on which location leaked.

The mistake is trying to solve Problem 1 by being more careful. You will not out discipline seven independent leak surfaces, three of which (browser cookies, editor caches, CI log retention) aren't even under your direct control at the moment of leak. You solve Problem 1 by making sure whatever's sitting in those locations is low stakes. You solve Problem 2 separately, by not letting the high stakes thing sit anywhere long enough to be found.

The workflow (copy this).

1. Every project gets a non production credential set as the default, full stop. When you scaffold a new project or clone one, the first you create points at a dev database, a sandbox API key, a staging bucket, never the real thing. This is true even for solo side projects where "staging" feels like theater. The point isn't the environment name, it's that the value in the file is one you'd be mildly annoyed, not alarmed, to see posted publicly.

2. Production credentials never touch a file on disk as a standing artifact. If you need prod access, it's requested at the moment you need it, a scoped, time limited token from your cloud provider's STS/IAM equivalent, a one time credential from a secrets manager, an SSH cert with a short TTL, and it expires on its own. You never write into a and forget it's there for the next six months.

3. Gitignore the credential shaped files before the first commit, not after the first leak., credentials.json, in the ignore file before finishes, so there is never a commit in history that contains one to scrub later.

4. Run a secret scanner locally, pre commit, cheap and fast. Gitleaks as a pre commit hook catches the "oops, pasted a key into a config file" case before it ever reaches a remote. This is a backstop for problem 1, not a substitute for making the credential non production in the first place, a scanner that catches a leaked staging key has saved you a rotation; a scanner that catches a leaked prod key has saved you an incident, and you'd rather not depend on catching it.

5. Rotate cloud CLI tokens and check what's cached, periodically, not obsessively., and similar directories accumulate long lived tokens from and sessions you forgot you ran. Once every so often, quarterly is plenty for a solo setup, glance at what's in there and clear what you don't recognize.

6. Treat agent transcripts and MCP config as a credential surface, not a debugging log. If you asked an agent to inspect environment variables or read a config file while troubleshooting, assume the value is now in a transcript stored somewhere. Don't paste production secrets into a chat to "let Claude see what's wrong", describe the shape of the problem instead, or use a scoped/rotated value for the debugging session.

The cheap substitute.

Produce the artifact.

The artifact here is a small, durable setup, not a document. Three pieces, all cheap:

1. A credential block, dropped into any new repo before the first commit:

2. A pre commit Gitleaks hook. With Gitleaks installed, wiring it into a repo's pre commit step is one config file:

This is the local, fast layer. A scheduled deeper pass (TruffleHog, or GitHub's own secret scanning if the repo is hosted there) is the second layer, and platform push protection, where available, is the backstop that catches what both of the above missed on the way out the door. You don't need all three for a solo repo; Gitleaks pre commit alone covers the overwhelming majority of the accidental paste case. Add the deeper/scheduled layer once a repo has other contributors, or once it holds anything you'd genuinely mind seeing public.

3. A one line personal checklist for new projects, the thing you actually check when scaffolding, not a document you write once and never reopen:

That's the whole artifact. It's small on purpose, the goal is that it survives being applied at 11pm on a project you're excited about, not that it's comprehensive.

The setup cost is three small artifacts at project start; everything downstream of it is free.

What this costs you.

Honestly: the non production default habit costs almost nothing. You were going to make a file anyway; making it point at sandbox values instead of real ones is the same amount of typing.

The pre commit scanner costs a few seconds per commit and, occasionally, a false positive prompt you have to dismiss, mildly annoying, not a real tax.

The genuine cost is in habit 2, not letting production credentials sit on disk as standing artifacts. If your cloud provider or infrastructure doesn't have a clean short lived credential story set up yet, "pull a scoped token on demand" is more setup than "paste the password into once." For a solo project where you're the only one who'll ever touch prod, and the credential's blast radius is bounded (a staging Stripe key, a personal droplet), this is a legitimate place to eat the risk rather than build the machinery, a prototype is not a bank, and building short lived credential infrastructure for a project with one user and no real money moving through it is solving a problem you don't have yet.

Where it stops being optional: the moment a credential's blast radius includes other people's data, real money, or an audience beyond you, a customer database, a production payment key, anything with an SLA. At that point the cost of not doing it (one bad afternoon, one leaked transcript, one forgotten on a machine that gets compromised) is categorically larger than the cost of doing it, and the calculus flips.

Pitfalls.
Believing retroactively fixes a secret already committed. Ignoring a file going forward doesn't remove it from history. If a secret ever lands in a commit, the fix is rotating the credential, not just adding a gitignore line after the fact, treat "already committed" as "already leaked," because reflogs, forks, and mirrors can outlive your local cleanup.
Treating the scanner as the plan. Gitleaks catches what you paste into tracked files. It does not see your shell history, your browser cookie jar, or your agent's transcript. If the whole strategy is "the scanner will catch it," you've solved the 20% you can automate and ignored the 80% you can't.
One for every environment, toggled by comments. This is how a prod value ends up copy pasted into the same file structure that gets casually shared, screenshotted, or read by a tool that has no idea one of the four blocks in the file is different from the other three.
Forgetting that cloud CLI auth is a standing credential too. and don't feel like "storing a secret" because there's no file you consciously wrote, but the token they cache behaves exactly like one, indefinitely, until you rotate or revoke it.
Pasting a real key into an agent chat "just to debug it." The transcript is now a copy of the secret, stored wherever your session history lives, outside of any of your git based scanning.

Common misconception.
"My secrets are safe because they're gitignored."

Gitignore protects one narrow thing: that file not getting committed to this git history going forward. It does nothing for shell history, cloud CLI caches, browser sessions, CI logs, or agent transcripts, five of the seven places credentials actually accumulate. Gitignore is necessary and worth exactly zero seconds of complacency about the rest.
"Secret scanning means I don't have to think about where credentials live."

A scanner is a backstop for the moment something almost went wrong. The habit that actually reduces incidents is upstream of that, making sure the thing sitting in your on any given day is a value you wouldn't mind rotating in public, so the scanner catching (or missing) it is a non event either way.

Check yourself.

You're setting up a new solo side project tonight. What's the one thing you do before writing any code that matters here?

Add the credential shaped block and point the default at sandbox/dev values before the first real commit, not after you notice you've been committing something sensitive.

Why is "it's gitignored" not sufficient reassurance on its own?

Gitignore only prevents future commits to that file in that repo. It does nothing for shell history, cloud CLI config caches, browser session stores, CI log output, or agent transcripts, the other places a credential can end up.

You just asked an agent to debug a failing API call by pasting the real production API key into the chat so it could see the value. What went wrong, and what should you have done instead?

The key is now stored in the session transcript, outside any git based scanning. You should have described the symptom (wrong length, wrong prefix, 401 vs 403) or let the agent inspect whether the variable is set and shaped correctly without you typing the actual value in, or used a scoped, disposable value for the debugging session instead of the real one.

A prod database password has been sitting in your local for four months because "I need it constantly." Is this always wrong?

Not always, for a genuinely solo, low stakes project it's a legitimate risk to eat rather than build short lived credential infrastructure for. It stops being acceptable once the blast radius includes other people's data, real money, or anything with an SLA, at that point the standing credential cost outweighs the setup cost of pulling a scoped token on demand.

You discover a secret was committed three commits ago, but you added it to since then. Is the credential still exposed?

Yes. Treat it as already leaked, rotate the credential. The gitignore entry stops future commits; it does not remove the value from history, and that history can persist in reflogs, forks, clones, or mirrors you don't control.

Where does layering Gitleaks + TruffleHog/SaaS scanning + platform push protection actually pay off, versus being overkill?

The full three layer stack earns its keep once a repo has other contributors or holds anything you'd mind seeing public. For a solo repo, a local Gitleaks pre commit hook alone covers the overwhelming majority of the realistic failure mode (accidental paste); adding the deeper scheduled layer before that point is process for its own sake.

Terms used.

See./dictionary.md for: ambient credential, secret scanning, short lived credential, blast radius, push protection.

Going deeper./L03 your machine is an environment.md, the broader frame this lesson sits inside: your laptop as an unmonitored environment with real blast radius./L05 agentic workflow hygiene.md, permission modes and allowlisting, for the agent side of "what can read my credentials."./L02 the yolo catalogue.md, the wider family of skip the check habits this lesson's two habits are drawn from././secrets management/ index.md, the deeper, org scale treatment of secret storage and rotation systems././production access discipline/ index.md, the human and process path to production this lesson deliberately doesn't cover././data custody/ index.md, for the adjacent question of who else's data you're responsible for, not just your own credentials././occupational hazards/ index.md, the rule catalogue this guide's habits feed into.


Part 9. Agentic Workflow Hygiene.

Agentic Workflow Hygiene.
The permission question isn't "ask every time or skip everything", it's six modes, an allowlist grammar, and a sandbox layer, and the one that matters most costs nothing to build.

Tier: Intermediate
Lesson handle: dev tooling hygiene/L05 agentic workflow hygiene

TL;DR.

isn't the only fast option anymore, and treating it as one is a stale mental model. Claude Code ships six permission modes, a separate sandboxing layer, and a rule grammar (allow/deny/ask) that lets you make broad categories of action fast without making everything fast. The habit worth building isn't "always confirm", it's "scope the allow, not the check." Build allowlists now, while it's just you and a droplet, and the exact same reflex is what a security review at a new org will ask you to already have.

Intuition.

Think of permission modes as a dial with six positions, not a switch with two. On one end: everything prompts (Manual). On the other: nothing does, not even writes to (Bypass). In between there's a real middle, modes that let file edits and safe shell commands fly through while still stopping at the edges (protected paths, escalations, unrecognized infra).

The mistake isn't using bypass mode. It's using it as your daily driver instead of a deliberate, contained tool. A container with no internet access and bypass mode on is a fine place to let an agent run wild, that's the documented use case. A bare Windows machine with SSH keys to your droplet and bypass mode on for six weeks straight is a different thing wearing the same flag.

What's actually happening.

Six modes exist, in increasing order of autonomy:
Manual (, alias manual), reads only; everything else prompts. The floor.
Edit automatically, auto approves file edits and common filesystem commands (mkdir, rm, mv, sed, etc.) inside your working directory. Protected paths and anything outside the working tree still prompt.
Plan, read only investigation; no writes until you approve the plan.
Auto, nothing prompts, but a separate classifier model reviews every action first and blocks scope escalation, unrecognized infra, or content injected instructions. This is Anthropic's "safer autonomy" layer, not the same thing as bypass. It falls back to prompting after repeated blocks, and a project's cannot turn it on for itself (has to come from your user settings or managed policy), specifically so a repo can't grant itself autonomy.
dontAsk, auto denies anything not explicitly allowlisted. Built for CI, not for you at the keyboard.
Bypass permissions (, same thing as ), skips essentially everything. Refuses to start as root/sudo outside a recognized sandbox. Docs are explicit: containers/VMs without internet access only.

That's the range. The middle three (acceptEdits, plan, auto) are where almost all of your daily work should live, because they let you move at bypass adjacent speed on 90% of actions while a narrow, well defined 10% still gets a checkpoint.

Five stops on the autonomy dial, E is the only one that needs a container around it.

The mechanism that makes the middle modes work isn't "trust the mode," it's allowlisting instead of disabling the check. In (project) or (user), permissions.allow / / take patterns like or. Deny always wins over allow. A handful of things stay non negotiable no matter what you allow:
Protected paths, (except worktrees), shell rc files, and similar, can't be auto approved for writes in any mode except bypass. permissions.allow does not override this; the protected path check runs before your allow rules are even consulted.
Content scoped ask rules, you can write a rule like under ask and it forces a prompt even in auto mode or under sandboxed auto allow. This is how you keep one specific command manual while everything else moves fast.

Both of those are the same signal, read two ways: the tool's own designers decided certain writes and certain commands are worth a forced pause no matter how you've configured trust. That's the threat model made visible, not vague caution, a specific list of "this category is different."

There's also a sandbox layer, separate from permission mode entirely: runs Bash commands isolated (Seatbelt on macOS, bubblewrap+socat on Linux/WSL2, native Windows isn't supported, so on your machine this means running under WSL2). Filesystem access defaults to your working dir plus a session temp dir; network access requires you to allowlist a domain on first use. Two sub modes: auto allow (sandboxed commands run silently, non sandboxable ones fall back to normal prompting) or regular permissions (sandboxed but still asks). If a command can't be sandboxed, Claude can retry it with the sandbox explicitly disabled for that one call, which then goes through your normal permission flow, so it's visible, not silent.

The workflow (copy this).

For a solo repo on your own droplet adjacent setup, a reasonable steady state:

Then per project, in, add only what that repo actually needs beyond the baseline, a deploy script, a specific test runner. Don't reach for in a project file; it won't take effect there by design, which is your cue that it belongs one level up in a place you control across all repos, not one a repo could grant itself.

When a task genuinely warrants full autonomy, a long batch job, a sweep across many files, something you want to walk away from, the move isn't to flip your daily driver to bypass. It's to open a container or VM for that task specifically, run bypass mode there, and let it burn without touching your real credentials or your real filesystem outside that box.

The cheap substitute.

Produce the artifact.

The actual deliverable here is small and durable: a allowlist that matches how you actually work, plus one ask rule for the two or three commands you never want to auto approve regardless of mode (a force push, a hard reset, an ). Write it once. It's the thing that transfers, an org's onboarding checklist will ask "what's your default Claude Code permission mode and what's allowlisted," and "I have a scoped allowlist with explicit ask rules on destructive git ops" is a five second, credible answer. "I run bypass and just watch the output" is not.

For worktree based review specifically: when a task is exploratory or you're not sure what the agent will try, use (or a plain ) to give it an isolated copy of the repo. You review the branch's full commit history and working state before merging, not just a final.

What this costs you.

Real cost: setting up the allowlist takes maybe twenty minutes once, and every new command category you hit will prompt once before you add it to allow. That's a small, front loaded tax.

Where it's not worth it: a genuinely throwaway prototype that will never see another person or another machine, running in a sandboxed VM you'll delete tonight. Bypass mode there is exactly the documented use case, don't build ceremony around a script you're deleting in an hour.

Where it is worth it: anything touching the droplet, anything with a Cloudflare tunnel or Tailscale route to something real, anything that will still exist next month. The tax is the same twenty minutes whether you pay it now on a solo project or later while onboarding somewhere with a security team watching. Paying it now is strictly cheaper.

Pitfalls.
Mistaking auto for bypass. Auto still has a classifier watching for scope escalation and injected instructions; bypass has nothing. They are not two names for the same speed.
Writing an allow rule you think covers a protected path, and being surprised it doesn't fire. It won't, protected path checks run first, unconditionally, outside bypass mode. This isn't a bug to route around; it's the one wall in the system that isn't configurable, on purpose.
Fetching immediately before relying on a safety check. Not a permission mode issue, but the same class of mistake: right before updates your view of the remote and can quietly defeat the protection it's supposed to give you. Lease then fetch then push, not the reverse.
Treating a container's bypass mode as a license to reuse real credentials inside it. The isolation is the filesystem and network boundary, not a guarantee about what secrets you handed the container on the way in.

Common misconception.
"Skip permissions is the only way to get real speed out of an agent."

Not since Auto mode shipped. The documented recommendation from Anthropic is Auto as the safer autonomous default, with bypass reserved for isolated containers/VMs without internet access. If your mental model is still "ask every time vs. skip everything," it's the two mode model talking, and it's a year out of date.
"If I allowlist broadly, I've basically recreated bypass mode anyway."

No, deny rules and protected path enforcement still apply on top of any allow rule, and ask rules still force prompts on the specific things you've flagged as irreversible. A broad allowlist with two or three sharp ask rules on destructive git ops is a materially different risk profile than bypass, even if it feels similarly fast day to day.

Check yourself.

What's the practical difference between Auto mode and Bypass mode?
Auto still routes every action through a classifier that blocks scope escalation, unrecognized infra, and injection driven actions, and it falls back to prompting after repeated blocks. Bypass skips checks entirely (with the narrow exception of a few hardcoded circuit breakers like ). Auto is autonomy with a second opinion; bypass is autonomy with none.

You put in your allow list. Does that let an agent freely wipe?
No. Protected path enforcement runs before allow rule evaluation and can't be overridden by an allow rule outside bypass mode. Your allow rule covers the shell command category; it doesn't unlock writes to a protected directory.

Why can't a project's own set for itself?
Specifically so a repo can't grant itself autonomy, a malicious or compromised project couldn't silently escalate the permission mode by shipping a settings file. It has to be set in your user level settings or org managed settings, i.e. somewhere the project you're operating on doesn't control.

You want one destructive command to always prompt no matter what mode you're in day to day. Where does that rule go?
In permissions.ask, with a content scoped pattern matching that command (e.g. ). Ask rules force a prompt even under sandboxed auto allow or full Auto mode, it's the one lever that overrides "fast" for a specific action you've singled out.

On Windows, what do you need for the sandbox layer (as opposed to permission modes) to work at all?
WSL2. Native Windows isn't supported for the bubblewrap+socat sandboxing mechanism, macOS gets Seatbelt with nothing extra to install, Linux/WSL2 needs bubblewrap and socat present.

An agent's final diff looks clean. Is that sufficient review for a task you ran with broad auto approval?
Not necessarily, a clean diff doesn't show you what the agent tried and discarded, or whether it touched something outside the diff along the way. Running exploratory or higher stakes work in an isolated worktree lets you inspect the process (commit history, intermediate states), not just the final state, before merging.

Terms used.

See./dictionary.md for: permission mode, protected path, allowlist/denylist/ask rule, classifier mediated autonomy, sandbox (Seatbelt/bubblewrap), git worktree, force with lease.

Going deeper././hardening ai generated code/ index.md, reviewing what an agent produced, once it exists (this lesson is about what it was allowed to do while producing it)././processes/mcp agent governance/ index.md, the org level version of this question, once agents run across a team rather than at one keyboard././git workflow/ index.md, worktree mechanics and branch discipline in more depth././production access discipline/ index.md, the human path equivalent of this lesson: what you're allowed to touch in prod, and with what standing authority./L02 the yolo catalogue.md, the full family of skip the check affordances, of which permission bypass is one entry./L06 reversibility at the keyboard.md, why the specific commands Auto mode blocks by default are a good proxy for "things engineers regret"


Part 10. Reversibility At The Keyboard.

Reversibility at the Keyboard.
If a mistake costs thirty seconds to undo, you can afford to make more mistakes. Reversibility isn't the cautious choice, it's the one that lets you keep moving fast.

Tier: Intermediate
Lesson handle:

TL;DR.

Speed doesn't come from skipping safety steps, it comes from making steps cheap to reverse so you never have to slow down to double check them. Branch even when you're solo, commit before you're sure, dry run before the real invocation, SELECT before you DELETE, LIMIT before you trust a predicate. Each of these costs a few keystrokes and turns a possible disaster into a or a re run. The reflog is the safety net under all of this on the git side, but it's local only, it expires, and a fresh clone doesn't have one. Know that before you lean on it.

Intuition.

Two engineers, same task: rewrite a migration script that touches 40,000 rows. Engineer A writes the DELETE, stares at the WHERE clause for a full minute, reads it three times, then runs it, total time: two minutes of held breath. Engineer B runs the identical WHERE clause as a SELECT first, sees rows come back where they expected, catches a boolean flip in four seconds, fixes it, and runs the real thing with actual confidence, total time: twenty seconds, no held breath.

Engineer B isn't more careful. Engineer B built a workflow where checking is nearly free, so they check every time instead of budgeting attention for the one time it matters. That's the whole lesson: reversibility isn't a tax on speed, it's what lets you stop paying the much larger tax of caution as vigilance. Careful attention is a depletable resource and it silently degrades under deadline pressure, the tenth deploy of the day gets less scrutiny than the first, and that's exactly the deploy the mistake happens on. A cheap undo doesn't degrade. It's still there at the tenth deploy same as the first.

What's actually happening.

There's a small set of local moves that convert "this is now expensive to undo" into "this is now nearly free to undo," and they all share the same shape: do the risky thing on a copy, or preview it before you commit to it, so the real version only ever runs once it's already been proven safe.

The fork that matters: is a preview cheap here? If yes, take it, it's nearly free. If no, that's the rare case that deserves actual ceremony.

Claude Code's Auto mode gives you a free signal for which operations land on the right side of that fork by default: it blocks, force push, /clear, and amending a commit you didn't just create, unless you explicitly ask for it in the moment. Anthropic didn't pick that list randomly. Those are the git operations that destroy local, uncommitted, or unpushed state with no prompt and no easy undo. It's a useful cross check: if you find yourself running one of those commands as a reflex, on autopilot, that's exactly the reflex this lesson is about retraining, not because the command is forbidden, but because it's the one category where "make it reversible first" actually requires a half second of thought instead of being automatic.

The other half of "what's actually happening" is honesty about what your safety net actually covers. The git reflog is real, and it saves people constantly, but it has three properties worth knowing cold before you rely on it under pressure:
Local only. The reflog lives in on the machine that made the commits. It doesn't get pushed, cloned, or backed up with the repo. If you the repo directory or the machine dies, the reflog dies with it.
It expires. Reachable commits sit in the reflog roughly 90 days by default; unreachable ones (already dropped from history) closer to 30. Past that window, is allowed to actually delete the objects.
A fresh clone has none. gives you the branches and tags, not the history of every reset, rebase, and amend that happened on someone else's machine. If you clone a repo, do something destructive, and want to undo it, there's no reflog trail, you're relying on whatever the remote actually has refs to.

None of that means the reflog is unreliable, for the case it's built for (I just did something dumb on my own machine within the last few months) it works essentially every time. It means the reflog is a recovery mechanism, not a reason to skip the cheaper move of just committing first.

The workflow (copy this).

A short loop you can run without thinking about it, for the situations that come up constantly:

Starting any work, solo or not:

Branching costs one command and gives you a clean master/main to fall back to no matter how the experiment goes. "I'm the only one touching this repo" is not a reason to skip it, it's a reason it's even cheaper, because there's no coordination overhead.

Mid experiment, before you're sure it's right:

Commit before confidence, not after. A commit you're not proud of still gives the reflog and the branch history something to recover to. You can always squash or rewrite the message later, you can't recover a state you never committed.

Trying something in parallel without disturbing your current branch:

A worktree is a second working directory checked out from the same repo, running in parallel to whatever's open in your main one, no stashing, no context switch tax, and no risk of the experiment's half finished state bleeding into the branch you actually care about.

Before running any command whose real invocation is destructive or hard to undo:

If the tool has a preview mode, that preview is the actual first step of running it, not an optional extra you skip when you're confident.

Before converting a read into a write in SQL:

The SELECT and the DELETE should differ only in the verb. If you retype the WHERE clause instead of copy pasting it, you've reintroduced the exact risk the preview was supposed to remove.

Before trusting a predicate you just wrote, on anything with side effects:

A row count or file count that's off by two orders of magnitude is usually a caught bug, not a coincidence. This is the cheapest possible check and it catches the single most common category of "I meant to touch 200 rows, I touched 40,000."

The cheap substitute.

Produce the artifact.

Two small, durable things, a project level checklist you actually keep near the terminal, and one settings tweak that makes the cheap habit the default instead of something you have to remember.

1. A "before I run this for real" checklist, drop this in a repo's or just keep it as a gist you paste from:

2. A settings nudge, not a workflow change. If you're on Claude Code, check that Auto mode's default git safety blocklist isn't something you've overridden with a broad allowlist rule. A rule like in permissions.allow defeats the exact protection described above, it means force push and stop prompting even in Auto mode. Scope it instead:

That allowlist covers the moves this lesson is about, branching, committing, worktrees, without silently re enabling the destructive ones Auto mode already blocks for a reason. See L05, Agentic Workflow Hygiene for the full allow/deny/ask mechanism this is built on.

What this costs you.

Honestly: almost nothing, for the specific moves in this lesson. A branch, a commit, a SELECT, a invocation, each is seconds, and each one you'd have spent anyway thinking about whether to trust the real thing. The entire pitch of this lesson is that these particular habits are net speed gains, not a tradeoff, the checking they replace was slower than the checking they add.

Where it's a real tradeoff: a genuine solo throwaway prototype, a script you'll run once, on synthetic data, that you'll delete in an hour, doesn't need a branch or a dry run. Ceremony there is pure overhead with no offsetting risk. The judgment call is just "does this touch anything I'd be sad to lose or embarrassed to have gotten wrong", if no, skip the workflow, that's what "contextual" means. The habits in this lesson earn their keep specifically on real data, real infra, or anything more than a few minutes from being thrown away.

Pitfalls.
Retyping the WHERE clause "from memory" for the DELETE instead of reusing exactly what you ran as the SELECT. This is the single most common way the whole technique fails, the preview and the real thing have to be the same query, or you've previewed something other than what you're about to run.
Treating the reflog as a backup instead of a recovery mechanism. It's for "I just did something dumb a minute ago on this machine," not "I need last month's history back" or "I need this from a machine that isn't the one in front of me."
Branching but never committing. A branch with nothing committed on it protects nothing, the risky move was leaving work uncommitted, and the branch alone doesn't fix that.
Dry running a command whose dry run mode doesn't actually exercise the failure path (some flags skip validation that only runs for real). Worth a quick skim of what the flag actually claims to check before trusting it fully for something high stakes.
Using a worktree but editing the same untracked files (like a local ) that both checkouts share on disk. Worktrees isolate the git state, not necessarily every file outside git's view.

Common misconception.
"Being reversible means being slow and careful."

Backwards. Reversibility is what lets you stop being slow and careful, because the failure mode it protects against is cheap to fix instead of requiring you to have prevented it in the first place. The engineer who commits constantly, branches for everything, and previews before every destructive command isn't the cautious one in the room, they're usually the fastest, because they're not the one who has to stop and reconstruct three hours of lost work.
"The reflog has my back, so I don't need to commit until I'm done."

The reflog only has entries for things you actually did, commits, resets, checkouts. Work that was never committed never entered the reflog at all. It recovers you from destructive git operations on committed history; it does not recover uncommitted changes in your working directory.

Check yourself.

You're about to run a DELETE with a WHERE clause you just wrote. What's the one line habit that catches most mistakes here, and why does it have to be the identical clause rather than a similar one?

Run a SELECT (or ) with the exact same WHERE clause first, and check the row count/sample against what you expect. It has to be identical, not similar, because the whole point is previewing what the real statement will actually match, if you retype the clause "close enough," you've validated a different query than the one you're about to run.

Why doesn't cloning a repo give you the previous owner's reflog, and what does that mean practically?

The reflog lives in on the machine where the operations happened, it's not part of the objects or refs that transfers. Practically: if you clone a repo and do something destructive, you can't reflog your way back to a state that only ever existed on someone else's machine (or your own machine before a fresh clone), you're limited to whatever the remote's actual refs still point to.

Name three git operations Claude Code's Auto mode blocks by default, and what they have in common.

Examples, force push, /, amending a commit you didn't just create, /clear. They have in common that they destroy local, uncommitted, or unpushed state, typically with no prompt of their own and no easy undo once run.

You're prototyping something you'll delete in an hour, on fake data. Do you still branch and commit constantly?

Not necessarily, this is the contextual case. If there's genuinely nothing here you'd be sad to lose or embarrassed to have gotten wrong, the ceremony is pure overhead with no offsetting risk, and it's fine to skip it. The habits earn their keep on real data, real infra, or anything you'd actually mind losing.

What's wrong with a Claude Code allowlist rule like "Bash(git )" in the context of this lesson?

It's too broad, it re enables auto approval for the destructive git operations (force push, etc.) that Auto mode deliberately blocks by default, undoing exactly the safety signal this lesson leans on. Scope the allowlist to the specific safe subcommands you actually want auto approved (, ) instead of the whole git surface.

You ran a predicate expecting it to match 200 rows and it matched 40,000. What do you do before running the write?

Treat the mismatch as a caught bug, not a coincidence, stop and re examine the predicate rather than proceeding. An order of magnitude gap between expected and actual matches is one of the cheapest and most reliable signals that something in the WHERE clause is wrong (a boolean flip, a missing condition, a join fan out), and it's exactly what the SELECT before DELETE habit is designed to surface.

Terms used.

See dictionary for: reflog, worktree, dry run, allowlist, Auto mode.

Going deeper.
L02, The YOLO Catalogue, the broader family of skip the check affordances this lesson's git/SQL moves are specific instances of
L05, Agentic Workflow Hygiene, the allow/deny/ask mechanism behind the settings artifact above, and why bypass belongs in a container
L07, The Verification Habit, what to do once the reversible step has run: actually reading the output, not just trusting it worked./git workflow/ index.md, team level git conventions (this lesson is the solo keyboard habits, not the team process)./production access discipline/ index.md, the human approval path to prod this lesson's local moves are building toward


Part 11. The Verification Habit.

The Verification Habit.
"It should work" is not a status. It's the sentence people remember saying right before the incident review.

Tier: Advanced
Lesson handle:

TL;DR.

"It should work" and "it works" are different claims, and the gap between them is exactly the part that costs
nothing to close while you're still sitting at the terminal and a lot to close later. The verification habit is
mechanical, not attitudinal: run the thing, read the actual output, and check the specific box you believe you
checked, not the first clause of the sentence. AI assisted workflows make this sharper, not softer: a confident
paragraph describing what an agent did reads identically whether the agent verified it or inferred it, and only one
of those paragraphs is true. This is also, unglamorously, the single fastest way to look trustworthy to a new team, before they know anything else about you, they'll notice whether your "done" holds up.

Intuition.

Think about the difference between these two sentences:
"The build passed and I hit the endpoint and saw the field."
"The build passed, so it should work."

Both take about the same amount of time to say. Only one of them required you to actually do the second half. The
first is a report of two observations. The second is a build result plus an inference wearing the build result's
confidence. Nobody says the second sentence intending to mislead, it's just that "the build passed" is true, easy
to check, and sitting right there, while "the endpoint returns the field" requires one more action that the build
passing made feel unnecessary.

The habit isn't "be more careful", that's not actionable. The habit is: before you say a compound claim, ask
which clauses you actually checked, and go check the ones you didn't.

What's actually happening.

A few things conspire to make "it should work" the default output of a fast moving session:

Compound claims collapse into their strongest clause. "Build passed, tests green, should be fine on staging" is
three different confidence levels flattened into one sentence. The build passing is verified. "Should be fine on
staging" is a guess wearing the build's certainty. Once it's said, it's very hard to tell, later, which part was
real.

Agentic workflows generate fluent summaries regardless of what actually happened. When Claude Code (or any
agent) finishes a task, it produces a coherent paragraph describing what it did. That paragraph is generated whether
the agent ran the endpoint and read the response, or read the code, decided it looked right, and described the
intended behavior as if observed. Both paragraphs are well formed English. Neither one announces which kind it is
unless you go looking, and "looking" here means checking the transcript for an actual tool call and an actual
response, not re reading the summary more carefully. This is the AI era sharpening of an old problem: junior
engineers have always been able to say "I tested it" about a test they only imagined running. What's new is the
sheer fluency and volume, a session can produce a dozen of these confident summaries in ten minutes, and each one
is a candidate for silent substitution of inference for evidence.

Verification is asymmetric in when it's cheap. Right now, in the terminal, with the server running and the
context loaded, checking a fact costs one command. An hour from now, after you've moved to the next task, it costs
reproducing the whole setup. A week from now, after a teammate reports the bug in production, it costs an incident
channel, a rollback decision, and someone asking "did you check this before you shipped it?"

The build passing is a real signal, it's just not the signal you're claiming. This is worth being precise
about, because dismissing the build check would be its own kind of overcorrection. A green build/typecheck tells
you the code is syntactically valid and internally consistent, that's genuinely useful information, and skipping
it would be silly. The failure mode isn't checking the build. It's letting the build's confidence bleed into claims
the build was never designed to support (that the endpoint returns the right shape, that the UI renders, that the
migration didn't drop a column).

A compound claim has to be pulled apart before you know what you actually checked.

The workflow (copy this).

This isn't a philosophy, it's four steps you run every time you're about to say or write "done," "fixed," "should
work," or "passes":
Name the specific box. Not "the feature works", "the endpoint returns a role field when
called with a valid ID." Vague claims can't be verified because they don't specify what verification would look
like.
Run it, don't reason about it. If the claim is about an endpoint, call the endpoint. If it's about a UI
state, look at the UI. If it's about a migration, query the table after running it. Reading the code and
deciding it looks correct is analysis, not verification, useful, but a different claim.
Read the actual output, not the exit code alone. A exit code means the process didn't crash; it doesn't
mean the response body has the field you think it has. curl the endpoint and read the JSON. Don't infer the
JSON from the code that presumably produced it.
State the compound claim as a list of checked clauses, not a single confident sentence. "Build passed. Hit. Response included. Confirmed in the DB the row actually has that value." Four
clauses, four checks, versus "should be good to go," one clause, zero checks, same word count.

When you're reviewing an agent's work (a Claude Code session, a teammate's PR description, your own memory of what
you did an hour ago), run the same four steps against their summary: pull the compound claim apart, find the
clause that's carrying weight without evidence, and go check that one specifically.

The cheap substitute.

For every place "it should work" wants to stand in for a check, there's a substitute that costs about the same
number of keystrokes:

None of these substitutes require new tools or new process. They cost one command each, executed while everything
is still warm, the server's running, the terminal's open, the context is loaded. That's the entire economic
argument: verification right now is a rounding error; verification later is a debugging session.

Produce the artifact.

Write yourself a personal definition of done, not a company process document, a one page habit you hold
yourself to, small enough to actually use. Something like:

Keep this where you'll actually see it, pinned in your editor, a CLAUDE.md snippet, whatever. The value isn't the
document, it's rereading the checklist item and noticing which box you were about to skip.

What this costs you.

Honestly: a few seconds to a couple of minutes per claim, depending on what "run it" means for that claim. Hitting
an endpoint with curl costs seconds. Reproducing a bug before believing it's fixed might cost a few minutes.
Querying a table after a migration costs one command. None of this is expensive in the moment, that's the whole
point of doing it in the moment instead of later.

Where it's genuinely not worth it: a solo throwaway script you're going to delete in ten minutes, a UI tweak so
trivial that "run it" and "read the output" are the same half second glance, exploratory code you're not shipping
anywhere. Applying full verification ceremony to a one off console.log debugging snippet is the overcorrection, this habit is for claims that leave the terminal: things you tell a teammate, commit, deploy, or hand off. If the
claim never travels, the cost of being wrong about it never travels either.

The real cost isn't time, it's the momentary friction of admitting you haven't actually checked something you were
about to assert with confidence. That friction is the whole mechanism, it's a small, repeatable moment of "wait,
did I actually see that" that gets cheaper with repetition until it's just how you talk.

Pitfalls.
Verifying the wrong clause. Confirming the build passed again and again while never touching the actual
behavioral claim. The build was never in question, the endpoint's field was.
Treating an agent's "I confirmed X" as itself the confirmation. It's a claim about a claim. Find the tool
call underneath it.
Stopping at the happy path. "I called the endpoint with a valid ID" checks one box; if the task also implied
"and it 404s properly on an invalid one," that's a second box, not a bonus.
Verification theater, running a check whose output you don't actually read, just to have run something. A
curl you didn't look at is not verification, it's a keystroke.
Letting "should work" stand because you're in a hurry, then forgetting you meant it as a guess by the time
someone asks about it next week. Say the hedge out loud (in the commit message, in the PR description, in the
chat) if you genuinely didn't verify, "should work, haven't hit the endpoint yet" is honest and fine; the failure
mode is dropping the hedge, not having one.

Common misconception.
"If the agent says it tested something, it tested it."

An agent's summary and an agent's actual tool call are two different things it produced. The summary is generated
to be readable; the tool call is what actually happened. They usually match. The cases where they don't are exactly
the cases this habit exists for, and you can't tell which case you're in from the summary alone, you have to look
at the transcript.
"Verification is about not trusting yourself."

It's about not trusting the sentence, which is a different target. You can be a completely competent engineer and
still write "should work" for something you didn't check, because the sentence was easy to write and the check was
one more step. This isn't a confidence problem, it's a one more step problem, and the fix is making the one more
step a reflex instead of an occasional afterthought.

Check yourself.

You say "the tests pass" about a bug fix. What's the one follow up question that tells you whether that claim actually covers the fix?

Does a test exercise the specific behavior that was broken? A green suite that never touches the changed code path
verifies nothing about the fix, it verifies the rest of the app didn't regress, which is a real but different
claim.

An agent tells you "I deployed the change and confirmed it's live." What's the cheapest way to check whether that's a verified claim or an inferred one?

Scroll to the actual tool call, did it run a deploy command and then a separate call that hit the live URL/health
check and read a response? If the transcript shows the deploy command and then straight to the summary with no
second call, "confirmed it's live" is an inference, not a verification.

Why is "build passed" a real signal but not sufficient evidence for "the feature works"?

A green build/typecheck verifies the code is syntactically valid and type consistent, genuinely useful, worth
having. It says nothing about runtime behavior: whether the endpoint returns the right shape, whether the UI
renders the new state, whether the migration actually changed the data. Different claim, different check.

You're about to say "should work" in a commit message. What's the minimum edit that turns it into an honest claim either way?

Either go run it and replace "should work" with what you actually observed, or keep "should work" but add the
honest hedge, "haven't verified against staging yet", so the claim's real confidence level travels with it
instead of getting rounded up by whoever reads it later.

Why does this habit specifically read as trustworthy to a new team, faster than most other signals?

Because it shows up immediately, in ordinary conversation, before anyone has evaluated your code quality or design
judgment. The gap between what someone claims and what they actually checked is visible within days, in standup,
in PR descriptions, in incident channels, and a new hire whose "done" reliably means "verified" gets trusted
faster than one whose "done" occasionally means "probably."

What's the failure mode of applying this habit to a ten minute throwaway debugging script?

Ceremony that doesn't pay for itself. If the claim never leaves the terminal, nobody sees it, nothing depends on
it, you're deleting the script right after, full verification is the overcorrection this lesson explicitly isn't
asking for. The habit is for claims that travel: commits, deploys, handoffs, anything someone else will act on.

Terms used.

See./dictionary.md for defined terms used in this lesson.

Going deeper.
L06 reversibility at the keyboard.md, reversibility is what makes it
cheap to act on a check that fails; this lesson is about making sure you actually run the check first.
L05 agentic workflow hygiene.md, the permission mode discipline that
governs what an agent is allowed to do; this lesson is about verifying what it actually did././hardening ai generated code/ index.md, the deeper
discipline of reviewing AI written code itself, once you've verified it runs././testing strategy/ index.md, the design questions the vague "verify it"
is drawing shorthand from: what tests exist, at what layer, covering which claims././incident response/ index.md, the far end of the cost curve this
lesson is arguing against: what an unverified "should work" turns into once it's in production.


Part 12. Reproducibility And The Shared Baseline.

Reproducibility and the Shared Baseline.
"Works on my machine" is a joke about an undocumented dependency, not a joke about a lazy engineer.

Tier: Advanced
Lesson handle: L08 reproducibility and the shared baseline

TL;DR.

Every project has a real, exact set of things it depends on to run: a Node version, a global CLI someone installed
eighteen months ago, an env var that's been sitting in a shell profile so long you forgot it was load bearing, a
linter config that only exists in your editor's memory. None of that is written down anywhere a second machine could
read it. That's not a philosophical problem, it's an inventory problem. The fix is cheap and incremental: commit
the lockfile, pin the tool versions, put the config in the repo instead of your head. You don't need Nix on day one.
You need the repo to stop assuming it's being opened by you, on this laptop, in this decade.

Intuition.

Think about what actually has to be true for and then "it runs" to hold:
The right major and minor version of the runtime is installed (not just "some Node").
Every dependency resolves to the same version it resolved to when you last tested it, not "compatible", identical.
Whatever global tools the scripts assume (a CLI, a compiler, a system library) are present and are the version
the scripts were written against.
The env vars the app reads on boot exist, with values that make sense for wherever it's running.
The formatter/linter agree with what your editor already auto fixes for you, so CI doesn't relitigate style you
never see fail locally.
If you're pairing an agent with the repo, Claude Code, in your case, its own settings (allowed commands,
hooks, MCP servers) travel with the project instead of living only in your global config.

Every one of those is currently true only because it's true on your machine, right now. None of it is asserted
anywhere the next clone, the next contributor, the next CI run, or the next year version of you can verify. That's
the whole failure mode: not that your setup is wrong, but that it's undocumented, which means it's unverifiable,
which means the day it silently stops being true, nobody notices until something breaks two layers away from the
actual cause.

What's actually happening.

"Works on my machine" bugs are almost always one of five things, and all five are things you can pin:
Runtime version drift. Node 22 on your machine, Node 18 pinned in the CI image, "latest LTS" for whoever
clones it next year. A feature you used quietly changes behavior, or a dependency's engines field silently
refuses to install.
Lockfile absence or staleness. package.json says; six months from now resolves to
with a changed default. Without a committed lockfile, "same dependencies" is a
promise nobody's keeping.
Global tool assumptions. A script calls a CLI that isn't in devDependencies, it's just "installed
globally", because you installed it globally once, for a different project, and forgot.
Config that lives in the tool, not the repo. Your editor auto formats on save with settings that exist only
in your editor's user preferences. Someone else's editor doesn't format the same way, and now every PR has
unrelated whitespace diffs, or CI fails a lint rule nobody locally reproduces.
Environment variables in a shell profile. or your PowerShell $PROFILE sets API BASE URL or a
feature flag, and the app has silently depended on it existing since the day you wrote that line. Clone the
repo somewhere without your profile and the app either crashes opaquely or, worse, runs with a different
default nobody documented existed.

None of these are exotic. They're the ordinary residue of moving fast solo, every one of them was the right call
in the moment (why write a for a project only you touch?) and every one of them becomes a debugging session
the day a second context shows up: a second machine, a contributor, a CI runner, or you in eight months having
upgraded your global toolchain for an unrelated project.

The gap between "works for me" and "declared" only costs anything once a second context arrives, but it always arrives.

The workflow (copy this).

This is the ordering that costs the least at each step, cheapest first:
Lockfile committed, always. If you're on pnpm (you are), is committed from the first
commit, full stop. in CI so a drifted lockfile fails loudly instead of quietly
installing something else.
Pin the runtime version in the repo, not your head. A / file, or the equivalent for
whatever version manager you land on (below). One line. Costs thirty seconds, saves the "why does
this only fail in CI" session.
Move tool config into the repo. ESLint/Prettier/tsconfig configs live in the repo already for most people, the miss is usually the editor config ( with format on save rules) and the agent
config. Claude Code project settings, allowlists, hooks, which MCP servers this repo
expects, belong in the repo for the same reason a linter config does: so the project carries its own rules
instead of depending on whoever's global config happens to be loaded.
Externalize env vars with a template, not a memory. Commit a with every var name and a
placeholder or safe default, never real values (this is the credential hygiene lesson's territory, see
L04, the point here is purely "is the shape of the
configuration documented," not "are the secrets safe").
Write down the bootstrap as commands, not tribal knowledge. A README section: clone, install, which env vars
to set and why, how to run it. If you can't paste four commands that take a stranger from clone to running app,
that's the actual gap, everything upstream of this step exists to make this step short and true.
Pick a reproducibility tool only once the above stops being enough. This is optional and contextual, see
the survey below. Most solo projects never need it.

The cheap substitute.

None of these cost meaningfully more time than the risky version. That's the actual argument, this isn't
"discipline vs. speed," it's "which of two equally fast options leaves a trail."

Produce the artifact.

Take one real repo you're actively touching and add the baseline in about ten minutes:

A minimal (names only, no real values):

A README bootstrap section that's actually enough for solo work:

And a minimal project level Claude Code settings file so the agent's operating rules travel with the repo instead
of living only in your global config:

That's the whole artifact. It's not Nix, it's not a devcontainer, it's four small files that turn "ask Ben how
this works" into "read four files."

What this costs you.

Real costs, stated plainly:
Pinning the runtime costs nothing meaningful, one file, checked once, touched again only on a deliberate
upgrade.
The lockfile costs a slightly larger diff on dependency bumps and occasional merge conflicts in it. Worth it
the moment more than one person or more than one machine touches the repo, arguably worth it solo too, since
"past you" counts as a second context.
Moving editor/agent config into the repo costs you having to think about what's project specific versus
personal preference, that's real effort, not free, and it's the one step in this lesson that's genuinely a
judgment call rather than a checkbox.
The README bootstrap section costs ten minutes and goes stale if you don't touch it when the setup changes, the actual maintenance cost is remembering to update it, not writing it once.
Full reproducibility tooling (Nix, devcontainers) is where the tradeoff can flip negative. For a solo
prototype, hours spent authoring a flake or a devcontainer spec buy you nothing over the README approach, because
there's no second machine yet to reproduce onto. This is the "not a bank" case named directly: don't build the
vault for money that doesn't exist yet.

The honest line: steps 1, 5 above are close to free and near universal, do them by default. Step 6 (a dedicated
reproducibility tool) is genuinely contextual, and for most of your solo work the README is the correct final
answer, not a placeholder for something more serious later.

Pitfalls.
Pinning the version and then never updating it. A frozen at a version three majors old is its own
kind of drift, pin deliberately, and revisit it when you deliberately upgrade, not by accident.
that lies. If it lists five vars but the app actually reads eight, you've documented a false
baseline that's worse than no baseline, because it looks authoritative.
Global agent settings creeping into a repo that other people will use. If your has
broad personal allowlists and none of that is scoped to the project, the project's
should still name what the project specifically needs, not everything you personally trust your agent to do.
Confusing "config in the repo" with "reproducible environment." Committing doesn't fix a Node
version mismatch, and pinning Node doesn't fix a missing system library. These are independent gaps; closing one
doesn't imply the others are closed.
Reaching for Nix/devcontainers as the first move instead of the last one. The heavy tools solve a real
problem, but they solve it at a real authoring and maintenance cost, paying that cost before you have a second
context to reproduce onto is pure overhead.

Common misconception.
"Reproducibility tooling (Nix, devcontainers) is what makes a project reproducible. If I haven't adopted one of
those, my project isn't reproducible yet."

Untrue in the way that matters here. A committed lockfile plus a pinned runtime plus a truthful README bootstrap
section gets you the overwhelming majority of practical reproducibility, clone, install, run, correctly, without
touching any of the heavier tools. Nix and devcontainers solve a narrower, deeper problem (byte for byte identical
environments down to system libraries, or a fully containerized dev environment for a team standardized on one
editor). Most projects, including most solo ones, never actually have that problem. Treating the heavy tools as the
starting line rather than an available upgrade is how reproducibility work turns into procrastination dressed up as
rigor.

Check yourself.

You clone your own repo onto a fresh machine with no dotfiles, no global npm packages, no prior setup. What's the first thing that breaks?

If you don't know the answer, that's the actual finding, it means something the project depends on is currently
undeclared. Common answers: wrong Node version silently installs different transitive deps, a missing env var
crashes on boot with an unhelpful error, or a script calls a global CLI that isn't documented anywhere.

Is a lockfile a version constraint or a version assertion, and why does the difference matter for a solo project?

An assertion, not a constraint. in package.json is a range; the lockfile pins the exact resolved
version everyone actually gets. For a solo project the difference matters the moment you reinstall six months
later on the same machine, without the lockfile, "the same project" quietly becomes a different set of
dependencies.

Name one piece of config currently sitting only in your editor's user preferences (not the repo) that, if it changed or vanished, would change how your code gets formatted or linted.

Format on save rules and editor level linter integration are the most common answer. If you can't name one, you've
likely already moved this into the repo, good. If you can, that's your next ten minute fix.

Why is a devcontainer or Nix flake sometimes the wrong first move for a new solo project, even though both are strictly more rigorous than a README?

Because rigor has an authoring and maintenance cost, and that cost only pays off once there's a second context
(teammate, second machine, CI parity requirement) to reproduce onto. Paying it before that context exists is
spending real time solving a problem you don't have yet.

Your lists four variables. The app actually reads seven at boot. What's the actual risk, concretely?

The next person (including future you) sets up the three undocumented vars either not at all, hitting an opaque
crash, or with a guessed value that happens to run without erroring, silently diverging from the intended
config. The file is now actively misleading rather than merely incomplete.

Terms used.

Lockfile, pinned runtime version, project level agent settings, devcontainer, Nix flake,
mise/asdf, see./dictionary.md for definitions.

Going deeper.
L03 your machine is an environment.md, the machine as environment
framing this lesson's config in repo habit extends.
L04 credential hygiene at the keyboard.md, 's
sibling concern: where the real values should and shouldn't live.
L05 agentic workflow hygiene.md, why project level
carries real weight beyond formatting convenience.
L09 working inside someone elses rules.md, the cutover this
lesson is quietly preparing for: a repo that already declares its own baseline is far cheaper to onboard a team
onto././environments/ index.md, the broader environments guide, for infrastructure level
environment parity beyond one engineer's local setup././docker/ index.md, containerization fundamentals underlying devcontainers.


Part 13. Working Inside Someone Elses Rules.

Working Inside Someone Else's Rules.
The cutover isn't when you join a team, it's the first time your habits meet a control you can't route around, and you find out what they were actually made of.

Tier: Expert
Lesson handle: dev tooling hygiene/L09 working inside someone elses rules

TL;DR.

Somewhere down the line you'll join an org (or a project inside one) where direct prod SSH doesn't exist, standing
database credentials aren't issued, and an agent running unattended overnight is not a thing that happens. That's
not a harder version of solo work, it's a different game with a referee. If your habits were built on scoped
approvals and reversible steps, the org's guardrails just formalize what your fingers already do, and you look
competent by default. If your habits were built on bypass flags, direct prod access, and long lived credentials
sitting in a, you now have to relearn your own workflow while a stranger is watching, under normal onboarding
pressure. Second skill this rung asks for: when a control is slow and you think it's wrong, arguing about it
productively instead of quietly working around it, because routing around a control doesn't just create risk, it
destroys the only evidence anyone had that the control was miscalibrated.

Intuition.

Think of it like learning to drive stick on an empty parking lot versus learning it in traffic. Both produce someone
who can operate the car. Only one of them produces someone who doesn't stall at the light with five cars behind
them. The parking lot doesn't punish bad habits, there's no traffic to reveal them. Solo dev work is the parking
lot: you can SSH into your own droplet as root, keep a DB credential in your shell profile, and let an agent
a scratch directory at 2am, and nothing downstream ever notices, because there is no downstream. The org
is the traffic. It has other cars, a light that actually turns red, and people who get hurt if you stall. The
skill you're missing isn't "operate the car", you already have that. It's "operate the car when the environment
enforces the rules you'd previously only been asked to follow."

What's actually happening.

Three affordances routinely disappear at the org boundary, and each one maps to a habit you can build for free
right now:

1. Direct prod SSH stops existing.
Solo, is just how you get onto the droplet. In an org with any maturity, prod access runs
through a bastion, a break glass request, a time boxed session, or a deploy pipeline that never gives you a shell
at all, you ship a change and observe its effect through logs and dashboards, not through vim on the box.

2. Standing database credentials stop existing.
Solo, a Postgres connection string with a real password lives in or your shell history because it's
convenient and nothing bad has happened yet. In an org, that credential is short lived, scoped to a role, issued
per session by a vault or an IAM backed proxy, and rotates out from under you if you try to hold onto it.

3. Unattended agent runs stop existing.
Solo, overnight against your own droplet is a productivity trick, you wake
up to a finished refactor. In an org, an agent operating with standing write access to shared infrastructure,
unreviewed, while nobody's watching, is precisely the scenario every agent governance policy exists to prevent (see
(././processes/mcp agent governance/ index.md) for the
org level version of this control).

None of these three are new rules invented to slow you down. They're the same argument L01 makes about your own
workflow, reversible beats fast but irreversible, applied at a scale where "irreversible" now includes other
people's data, other people's on call pages, and other people's trust in the platform. The org didn't discover a
new kind of risk. It just has enough blast radius that the risk stopped being hypothetical.

Same three affordances, formalized, the question is whether your habits already occupied that shape.

The part that actually costs you isn't learning the new tool (Vault, a bastion client, an approval queue). It's
unlearning the reflex. If your fingers type without thinking, or is
muscle memory before you've even read what the agent is about to do, the org's controls don't feel like a new step
in your workflow, they feel like your workflow being taken away. That reads, to you and to observers, as
friction and hesitation in week one, exactly when you're trying to look competent.

The workflow (copy this).

When a control blocks something you'd normally just do, run this sequence before you route around it or silently
comply out of politeness:
Name the risk you think the control protects against, out loud or in writing, before you argue anything.
"This exists so nobody can exfiltrate customer PII through a personal laptop" is a different conversation than
"this exists to slow me down." If you can't name the risk, you're not ready to argue the control yet, ask what
it's for first.
Check whether your actual need matches the risk the control targets. Often it doesn't, you don't need
standing prod access, you need to read one log line. You don't need the DB password, you need to confirm one
row updated. Most friction is a scope mismatch, not a genuine access requirement.
Propose the cheaper alternative that addresses the same risk. Not "let me have the access", "can I get a
read replica connection," "can I get a time boxed session that auto expires in an hour," "can support pull the
one log line I need." You're not negotiating away the control, you're offering it an easier job.
Accept "no" as an answer, not a personal defeat. If the answer is no, the control stands and you work
within it. This is the step people skip, a "no" from a control owner who has more context than you feels like
an obstacle, but it's usually information you don't have yet (a past incident, a compliance requirement, a
scar).
If you still think it's wrong, escalate through the control's owner, not around it. Bring the same risk
framing to whoever owns the policy. Maybe you're right and it changes. Maybe you're missing context and you
learn something. Either way the control gets tested by argument, which is the only way a miscalibrated control
ever gets fixed.

What you never do is step five's evil twin: quietly finding a workaround because arguing felt slower than just
getting it done. That move looks like it saves time. It spends two things you can't easily get back, see
"What this costs you" below.

The cheap substitute.

For each affordance that disappears at the org boundary, here's the version that costs almost nothing to practice
now, solo, before anyone's enforcing it:

Instead of direct root SSH to prod, practice routing changes through the same path you'll use at deploy time:
a script, a that triggers a deploy, a documented runbook step, rather than an ad hoc shell session. On
the droplet, this can be as simple as "the only way I update the panelops service is via the deploy script, never
by hand editing files over SSH," even though nothing stops you from doing it by hand. The habit is treating SSH as
diagnostic only, not as the mechanism of change. See
(././production access discipline/ index.md) for the fuller
human side treatment of this path.

Instead of a standing DB password in, practice a credential that expires. This doesn't require
enterprise tooling solo: a style scoped local file you regenerate per session, a Tailscale gated
connection that only reaches the DB while your machine is on the tailnet, or simply not keeping a production
connection string anywhere that outlives the terminal session that needed it. The muscle you're building is
"credentials are things I fetch when needed," not "credentials are things I store." L04 covers the fuller
inventory of where these accumulate.

Instead of unattended bypass agent runs against real infrastructure, practice scoping the agent's blast
radius to match what you'd be comfortable an org auditing. Run it inside a devcontainer or VM when it needs to move
fast and unsupervised, and reach for an allowlist (permissions.allow rules, content scoped ask rules on the
commands you actually care about) when it's touching something with a real address. This is the direct subject of
L05, the habit that transfers here is "I already know what my agent is and isn't allowed to touch without me,"
which is precisely what an org's agent policy is going to ask you to declare explicitly.

The common thread: none of these substitutes are slower in a way you'd notice day to day. A scoped credential you
fetch takes one extra command. A deploy script you already wrote takes the same one command as SSH did. An
allowlisted agent run costs you five minutes once, up front, to write the allowlist. What they buy you is that when
an org hands you the equivalent formal version, a vault client, a bastion, an agent policy, you already know the
shape of what to do with it.

Produce the artifact.

Write down, for your own droplet setup, the three line version of "what I'd have to show someone" for each
affordance, not to enforce it on yourself today, but so you know exactly what gap exists between your solo setup
and an org shaped one:

This is a five minute artifact, not a project. The point isn't to close every gap today, some of them (the DB
credential rotation, in particular) are genuinely not worth solo effort right now. The point is that you can name
the gap in one sentence per line instead of discovering it during onboarding week when someone asks "how do you
usually access prod?" and the honest answer makes you flinch.

What this costs you.

Being honest about the tradeoff: every substitute above trades a small amount of solo convenience for readiness
you don't get to cash in until the org boundary actually arrives. If that boundary never arrives, you stay solo,
or you always land at small shops with no formal controls, some of this investment doesn't pay off. That's a real
possibility, not a scare tactic, and it's fine to weigh it that way.

Where it isn't worth it: a genuinely disposable prototype, a droplet you're going to tear down next week, a DB with
nothing in it but seed data. Scoped credentials and deploy scripts for a project with a two day lifespan are
ceremony with no return, L01's "reversible vs irreversible" test still applies, and a throwaway box is reversible
by construction.

Where it is worth it: anything that's actually your production posture, panelops, the droplet other services
depend on, the DB with real user data even if the "users" are just you and a handful of testers. That's the stuff
that either transfers into an org context for free, or has to be relearned exactly when relearning is most
expensive: in front of new colleagues, on a deadline, while also learning everyone's names.

Pitfalls.
Treating the control as the enemy. The person who owns the bastion or the credential vault isn't slowing you
down for sport, they're carrying an incident scar you don't have yet. Ask what happened before you assume
what's wrong is the process.
Silently complying while resenting it. Complying without ever raising the risk mismatch conversation means a
genuinely bad control never gets fixed, and you never build the muscle of arguing productively, you just get
quietly slower and unhappier.
Silently routing around it. The opposite failure, and the more expensive one, see the misconception below.
Confusing "I don't have access" with "I can't get my work done." Almost always there's a scoped version of
the access that does the job. Ask for that before concluding the control is blocking you.
Bringing the argument to the wrong person. Relitigating a policy with the teammate enforcing it, instead of
the person who owns it, wastes both your time and reads as pushing on the wrong lever.

Common misconception.
"If I can get around the control and get the work done faster, that's proof the control was miscalibrated, I'm just being efficient."

Routing around a control doesn't prove it was wrong. It destroys the only evidence anyone had for evaluating it
either way. A control that's tested by argument and found wanting gets fixed, someone with the authority to
change it saw the mismatch and acted on it. A control that's quietly bypassed looks, from the outside, exactly like
a control that's working: no incidents, no complaints, everything green. The org keeps enforcing a rule that one
person has secretly opted out of, nobody learns it needs fixing, and the next person who hits the same friction
has no idea a workaround even exists, or worse, finds the workaround you left behind and inherits the risk you
took on without ever agreeing to it. The efficient move and the trust destroying move are the same move here.
Arguing and losing costs you a conversation. Routing around and getting caught costs you the thing that makes
"give this person more access" a decision anyone wants to make.

Check yourself.

You SSH into your droplet to fix something broken in prod. What's the org shaped version of what you just did?

Diagnose over SSH if you must, but ship the fix through the same deploy path you'd use for any other change, not
by hand editing the file you found broken. If the org has a bastion or time boxed access model, the diagnostic SSH
itself is also scoped and logged, not a standing root session.

A new team's vault issues you a DB credential that expires in one hour. Your task will take three. What's the move, request a longer lived credential, or something else?

Request a fresh short lived credential again when the first expires, or ask whether the task can be split so each
session's access matches its actual need. Asking for a longer lived credential to avoid the minor friction of
re issuing is exactly the reflex this lesson is about, it optimizes your five minutes against a risk model you
didn't design and don't fully see.

You think a required approval step for a routine deploy is pure ceremony, it always gets rubber stamped. What's the productive move?

Say so to whoever owns the approval policy, with the specific pattern you've observed ("last twelve deploys of this
type were all auto approved within a minute, is this gate still catching anything?"), and propose a cheaper
version (auto approve for that deploy class under a size/risk threshold). Don't just start skipping the step
yourself because you've privately concluded it's theater.

Your agent needs to touch a shared staging database as part of an overnight run. What replaces "just run it with bypass permissions and check in the morning"?

Scope the run to an allowlist that covers exactly the commands it needs against that database, or confine it to
its own isolated copy/branch of the data so an error there can't reach anything shared. The overnight unattended
part is fine, the standing bypass against shared infrastructure part is what an org's agent policy exists to stop.

You quietly find a way around a slow approval process, ship your change, and it works fine. What did that actually cost, even though nothing broke?

It cost the control owner the chance to learn the process was too slow for cases like yours, and it cost you the
trust that comes from being someone who raises friction instead of dissolving it unilaterally. The next person who
hits the same wall has no idea you found a way through, and the process stays exactly as slow as it was.

Terms used.

See (./dictionary.md) for: bastion, break glass access, scoped credential, allowlist,
blast radius.

Going deeper.
(././production access discipline/ index.md), the human path
to prod this lesson assumes: what a bastion, break glass request, or deploy only access model actually looks like
day to day.
(././processes/mcp agent governance/ index.md), the
org level version of the agent run control this lesson covers from the individual side.
(./L01 hygiene is an economic argument.md), the cutover cost model
this whole guide is built on, applied here at the org boundary specifically.
(./L05 agentic workflow hygiene.md), the allowlist mechanism that's the
cheap substitute for bypass, referenced above.
(./L06 reversibility at the keyboard.md), why the org's controls are
mostly just reversibility enforced by policy instead of by habit., the broader
skill of disagreeing productively with a team, of which arguing a control is one instance.


Part 14. Setting The Standard.

Setting the Standard.
A control other engineers route around is worse than no control at all, it manufactures false confidence in a check that isn't actually happening, while the real behavior drifts underground where nobody can see it drift.

Tier: Master
Lesson handle:

TL;DR.

L01 L09 were about your own fingers. This one is about designing what other people's fingers memorize, repo templates, bootstrap scripts, allowlists, break glass docs. The only design goal that matters: make the safe path faster to reach for than the unsafe one, for the specific commands people actually run at 4pm on a deadline. If the safe path requires more typing, more waiting, or more asking than the workaround, you haven't set a standard, you've set a suggestion, and suggestions lose to deadlines every time. Rank your battles by irreversibility, not by how much a habit annoys you personally. Tell people plainly which rules are load bearing (will actually stop a bad outcome) versus preference (you just like it that way), mixing those two into one undifferentiated wall of rules is how both get ignored. And build a documented, logged break glass path for every hard rule, because the alternative to "documented exception" is not "no exception," it's "silent exception."

Intuition.

Picture the two ways a rule dies. One: nobody follows it and everyone knows nobody follows it, annoying, visible, gets fixed or formally dropped eventually. Two: nobody follows it, but the dashboard says compliance is at 94%, because the enforcement only checks the paved road and everyone left the paved road months ago. The second one is far more dangerous, because it produces confident wrong beliefs in an incident review, "we require the sandboxed CI runner for deploys" said with a straight face, while the actual last three deploys went out via someone's laptop and a personal token, because the sandboxed runner takes eleven minutes and the laptop takes forty seconds.

You cannot out lecture that gap. You can only close it by making the paved road the faster road, and by admitting out loud which rules you'd actually block a deploy over versus which ones are just the house style. Everything below is mechanics for doing that.

What's actually happening.

Three failure modes recur when an engineer who has good personal hygiene (L01 L09) tries to make it a team's hygiene:

1. The control is correct but slower, so it gets routed around invisibly. A standing production database credential is a real risk (L04), but if the on demand alternative means filing a ticket and waiting twenty minutes, the standing credential will still be sitting in someone's by next sprint, because it was never actually removed, just discouraged. The rule didn't fail because people are lazy. It failed because you asked them to trade a keystroke for a form.

2. Every rule is presented with equal weight, so none of them are. A settings.json with forty permissions.deny entries where three prevent an unrecoverable prod incident and thirty seven are "please don't reformat files you didn't touch" reads, to a new hire, as thirty seven mv requests to memorize. They'll learn to past the whole file the first time it blocks something urgent, because nothing in the file told them which three lines were the ones that actually mattered.

3. The enforcer becomes the process police, and the team learns to hide from the police instead of from the risk. If your presence in a PR review or a pairing session reads as "here comes the guy who's going to make me undo my afternoon," people stop showing you drafts, stop mentioning the workaround they used, stop asking before they route around something. You lose the thing hygiene actually buys you, visibility, and keep only the friction.

The fix for all three is the same shape: rank by irreversibility, subsidize the safe path until it's the fast path, and be explicit about which lines are load bearing.

Compliance you have to enforce is compliance you've already half lost, the fork happens at setup time, not at review time.

The workflow (copy this).

This is a repeatable loop for introducing or updating a standard, not a one time document:
Name the risk in one sentence, and name the specific irreversible outcome it prevents. Not "we require code review", "we require review on anything that touches the payments webhook because a bad deploy there charges real cards and there's no undo." If you can't state the irreversible outcome, this is a preference, not a standard, label it that way (see step 4).
Find or build the version of the safe path that's actually faster. Test it yourself, timed, against the workaround. If the on demand credential flow is slower than pasting a token from 1Password, fix the flow before you write the policy, a policy that loses a speed test is a policy that loses, full stop.
Ship the default in the artifact people copy, not in a doc they're supposed to read. A repo template with the allowlist already in, a bootstrap script that provisions the scoped credential automatically, a devcontainer that already has the sandbox on. Nobody reads the wiki page before their first commit; everybody inherits what's already in the file they cloned.
Tag every rule load bearing or preference, out loud, in the same place people see the rule. A short comment is enough: versus. This single move does more for compliance than any enforcement mechanism, because it tells people exactly where they're allowed to use judgment.
Write the break glass path before someone needs it at 2am. Every hard rule needs a documented, logged exception procedure, who can invoke it, what it costs (a Slack post, a follow up ticket, an auto expiring grant), and that it's logged automatically rather than trusted to memory. An unwritten exception path doesn't mean the rule never gets broken. It means it gets broken silently, with no record, by whoever is most stressed and least equipped to make that call carefully.
Review the gap between dashboard and reality on a schedule, not just after an incident. Ask "when did someone last actually need the break glass path, and did they use it or route around the rule entirely?" If break glass usage is near zero and the rule is old, that's not proof of compliance, check whether it's proof nobody needed the rule's protection, or proof everyone quietly stopped touching the paved road.

The cheap substitute.

For every affordance you're tempted to just forbid, there's a version that costs the team almost nothing and beats the workaround on convenience:

The pattern in every row: don't make the safe thing available, make it the default, pre provisioned, pre scripted, pre committed to the template, so choosing it takes no extra thought.

Produce the artifact.

Something concrete you actually ship, sized for a small team or a solo project that's about to gain a second contributor:
A repo bootstrap that sets the defaults, not just documents them. In your project template (or a setup.sh new contributors run once), commit:
with a starter permissions.allow list covering read only and common build/test commands, so a fresh clone doesn't start everyone in a fully manual or fully bypassed mode by accident.
A with obviously fake values and a one line comment pointing at where real (non prod) credentials come from, making the "boring accident" (L04) the path of least resistance from the very first clone.
A entry for whatever your on demand credential or deploy flow is, even if today it's a two line wrapper around a droplet SSH call, the point is it exists and it's one command.
A SECURITY.md (or top comment in your main README) with exactly this shape:
One review checklist line, not a full audit. Add "did this PR route around a load bearing rule without using break glass?" as one line in your existing review checklist, not a new process, just a question that has to be answered rather than assumed.

That's the whole artifact. It's small on purpose, a standard that fits on one screen gets read; a standard that requires a wiki gets skimmed once and then ignored.

What this costs you.

Being honest about the tradeoff, not selling it as free:
Writing the load bearing/preference split costs you an afternoon and some discomfort, because it forces you to admit some of your rules are taste, not safety, and taste rules you can't defend as load bearing will get challenged, correctly, by someone who wants to move faster your way instead.
Subsidizing the safe path (building the on demand credential script, the deploy wrapper) costs real engineering time up front, sometimes more time than the workaround would ever have cost in aggregate, especially on a two person team where the "incident" this prevents may never happen. On a solo prototype or a two week hackathon project, skip this lesson entirely; there's no second person's fingers to design for yet, and the ROI on infrastructure like this needs an actual team to pay off.
Break glass paths cost you some of your absolutism. If you build a documented exception process, people will use it, sometimes for things you'd have preferred they just. didn't do. That's the price of the alternative being silent violation instead. A locked door people jump the fence for is not more secure than a gate with a logged key.
Becoming the person who tags rules load bearing vs. preference costs you the easy authority of "because I said so." You'll be asked to justify the load bearing ones with the actual irreversible outcome, out loud, and sometimes you won't have a good enough answer, which means the rule was preference all along and you should relabel it, not defend it harder.

The tradeoff is not worth paying at all until there's a second engineer, a scaling team, or an org boundary in view. Before that, this entire lesson is premature, L01 through L09 are the ones that pay off solo; this one pays off exactly when other people's fingers start mattering.

Pitfalls.
Writing the standard and never testing the safe path against a stopwatch. If you haven't timed it against the workaround, you don't actually know it wins, you're hoping it does.
Treating "we have a policy doc" as equivalent to "we have a habit." A doc nobody's bootstrap script enforces is a doc nobody's fingers learned.
Forbidding without a break glass path, which doesn't prevent the exception, it just makes the exception unlogged and unowned.
Enforcing everything with equal intensity, which trains the team to resent the whole system rather than respect the three rules that actually matter.
Reviewing the dashboard instead of the actual last five deploys. A compliance percentage measures who's still on the paved road, not whether the paved road still goes anywhere anyone needs to go.
Becoming the single point of enforcement. If every check runs through your personal review, the standard dies the week you're on vacation, push it into CI, templates, and scripts instead of into your continued vigilance.

Common misconception.
"If I write the rule down clearly enough, people will follow it."

Clarity was never the bottleneck. Most routed around rules were perfectly clear, everyone knew not to SSH straight into prod, they did it anyway because the sanctioned path was slower and nobody had built the fast alternative yet. The lesson isn't "write clearer rules." It's "make the rule following path win on speed, and be honest about which rules are worth spending that engineering effort on."
"A break glass path is an admission that the rule doesn't really matter."

It's the opposite, it's what makes the rule survivable under real pressure. A rule with no exception path gets broken exactly as often, just without the log entry, the follow up ticket, or the chance to notice the rule was miscalibrated.

Check yourself.

You've just written a settings.json allowlist for a new repo template. What's the one question that tells you whether it'll actually get used?

Whether it's faster than what people currently do without it. If a developer's existing habit (bypass, or asking you directly) is still quicker than working within the allowlist, the allowlist will be dead within a sprint no matter how complete it is.

Someone on your team used the break glass path three times this month for the same rule. What does that tell you, and what do you do?

It tells you the rule and the safe path are miscalibrated for a real, recurring need, not that the person is undisciplined. Investigate what they actually needed each time and either fix the safe path to cover it or reconsider whether the rule should be load bearing at all.

A rule in your SECURITY.md hasn't triggered a single break glass request in six months. Is that good news?

Not necessarily, check whether it's because the rule is well designed and rarely conflicts with real work, or because everyone quietly stopped touching that part of the system, or worse, quietly routes around it without logging anything. Silence is ambiguous; look at actual recent activity, not just the absence of exception requests.

Why label rules "load bearing" vs. "preference" instead of just listing every rule with equal weight?

Because an undifferentiated list forces every reader to guess which rules are safe to bend under deadline pressure, and they'll guess wrong in both directions, sometimes bending a real safety rule, sometimes over complying with something that was only ever your taste. Explicit labeling lets people use judgment exactly where judgment is safe to use.

You're reviewing a junior engineer's PR and notice they routed around a load bearing rule without using break glass. What's the productive first move?

Ask what made the sanctioned path harder to reach for in that moment, before addressing the violation itself, the answer usually points at a real gap in the safe path (too slow, undocumented, missing from the template) rather than a discipline problem, and fixing that gap prevents the next ten instances instead of just this one.

What's the actual cost/benefit line for building this kind of team facing hygiene on a solo two week prototype?

Almost always not worth it, there's no second person's fingers to protect yet, and the engineering time spent on bootstrap scripts and break glass docs has no one to pay it back. This lesson earns its keep once a second contributor, a scaling team, or an org handoff is actually on the horizon (see L09), not before.

Terms used.

See./dictionary.md for: load bearing rule, break glass path, paved road, allowlist, on demand credential, sandbox.

Going deeper.
L09 working inside someone elses rules.md, the cutover this lesson is designing for on the other side.
L05 agentic workflow hygiene.md, the allowlist mechanics (allow/deny/ask, protected paths) this lesson assumes and builds templates around.
L04 credential hygiene at the keyboard.md, the on demand credential substitute in more depth.
L06 reversibility at the keyboard.md, and the other cheap substitutes referenced in the table above././production access discipline/ index.md, the human approval path to prod this lesson's break glass process should route through at org scale././staff level thinking/ index.md, the broader discipline of ranking battles and choosing what to formalize versus let ride././habit formation/ index.md, the mechanics of why a default beats a documented preference for changing what fingers actually do.


Part 15. Debug.

Debug: when local tooling actually breaks something.

This page is not about spotting a mistake before it happens, that's the rest of the guide. This is what to do in
the ten minutes after you've already force pushed over someone's branch, or watched an agent run something you
didn't read, or realized the DATABASE URL in your shell was still pointed at prod. Bookmark it. You want to be
reading a runbook in that moment, not reconstructing one from memory while your pulse is up.

The tone here is intentionally flat and procedural. None of these are character failures. They're all things that
happen to fast solo engineers, because moving fast is the entire point and the small number of genuinely
irreversible actions are exactly the ones that don't announce themselves in advance.

Failure taxonomy.

Each entry: the signature (how you notice), and the first move, before you do anything else.

Force pushed over someone's work.

Signature: a teammate says "where did my commits go," or on the shared branch is shorter than you
remember, or CI reports a build for a commit that no longer exists on the branch.
First move: stop pushing. Do not force push again "to fix it." Ask the teammate for their local branch state, if their machine still has the commits, this is a five minute problem, not a recovery tool problem.

Committed a secret.

Signature: a push protection block, a Gitleaks/TruffleHog alert, or you just notice mid diff that a
value made it into a commit.
First move: treat the secret as burned the instant it left your machine, not the instant someone proves it was
used. Rotation starts now, before you touch the git history at all. See Recovery by category below, order matters
here and it's counterintuitive.

Deleted the wrong branch.

Signature: or a GitHub/GitLab UI delete, then you go looking for a branch that isn't in the
list.
First move: if you have any local ref to it (a checkout, a fetch, an open worktree), don't fetch or prune
anything else on top of it, that's how a recoverable ref stops being recoverable.

An agent ran something destructive you did not read.

Signature: you glance up from another window and Claude Code has already moved past a command you'd have
stopped to think about, a rm, a migration, a push, and you can't reconstruct from the visible transcript alone
whether it did what it says it did.
First move: don't ask the agent "did that work" and accept the answer. Verify independently first, the whole
point of this failure mode is that a confident summary and a correct action are not the same thing. See "Reviewing
what an agent did" below.

Ran a migration against the wrong database.

Signature: a schema change lands on staging when you meant local, or on prod when you meant staging, usually
discovered because something downstream breaks, not because the migration tool complained.
First move: don't run a compensating migration yet. Confirm which database actually took the change (connection
string, row counts, SELECT against a table you know the shape of) before you decide what "undo" even means.

in the wrong directory.

Signature: a shell prompt that returns instantly instead of taking a beat, or files missing from a directory
you didn't mean to touch.
First move: stop typing. Don't cd around trying to confirm the damage, you might be about to overwrite
recoverable state (e.g. an editor swap file, an OS trash/recycle path) by creating new files in the same spot.

Dropped a table.

Signature: you ran the DDL, or an agent did, and only after does it register which environment the connection
was pointed at.
First move: stop write traffic to that database if you can (pause the app, revoke the credential) before
anything else writes over the space the dropped table's data occupied.

bypassed the hook that would have caught it.

Signature: something ships, a bad commit message, a lint failure, a secret, that the pre commit/pre push hook
exists specifically to catch, and you only notice downstream (CI failure, a scanner alert, a teammate's comment).
First move: don't re run the hook after the fact and call it fixed, the artifact it would have blocked is
already out (pushed, deployed, merged). Treat this like the failure the hook was built for, not like a formality you
skipped.

The first two minutes.

Before any recovery step:
Stop. Don't run another command that touches the same area, no more pushes, no more deletes, no more
migrations. The most common way a recoverable mistake becomes unrecoverable is a second action taken to "fix"
the first one before you've confirmed what actually happened.
Do not close the terminal. Your scrollback is the only record of exactly what ran, in what order, with what
output. If you're in a Claude Code session, don't start a fresh one yet either, the transcript is the same kind
of evidence.
Do not, don't clone fresh, don't clear anything. The reflog and any dangling objects are your
recovery path for git mistakes, and both are local machine, ephemeral, and easy to destroy by "cleaning up."
Read the actual output, not what you assume it says. This is the same muscle as the verification habit, under adrenaline it's the first thing people skip, and it's the
thing that tells you whether you're looking at a 30 second fix or a real incident.

Recovery by category.

Git: reflog and dangling objects.

records where HEAD and your branches have pointed, independent of the current state of any branch, this is what survives a bad, a bad force push (on your machine's view of it), or an accidental
branch delete, as long as the commit was ever checked out or committed locally.

If the branch is gone but you never checked it out locally (e.g. you only ever saw it on the remote), the reflog
won't have it, this only helps for state that existed on your machine. Reflog entries also expire (roughly 90
days for commits still reachable from a branch, 30 for ones that aren't), so this is a "days to weeks" safety net,
not a permanent one.

If reflog doesn't have it, dangling commits (ones no ref points to, but git hasn't garbage collected yet) are the
next layer:

Restoring from a remote.

If a teammate's copy, GitHub/GitLab's server side ref, or a CI checkout still has the commits, that's usually faster
and more certain than local reflog archaeology:

For a force push that hasn't been overwritten again since, GitHub/GitLab both keep a short window of "ref updated"
events in some form, worth checking the platform UI before assuming the only copy was local.

Credential revocation and rotation.

The order here is the part people get backwards under stress: rotate before you clean history. Removing the
secret from a commit (, BFG, or just amending) does nothing about the fact that the credential was
already valid and already exposed the moment it left your machine, anyone who cloned, forked, or has cached CI
logs still has the old value, and scrubbing history doesn't reach them. Revoking/rotating the actual credential is
the step that matters; the history cleanup is cosmetic by comparison and can happen after, at your leisure.

Sequence:
Rotate the credential at its source (cloud provider console, database user, API key issuer), this is the only
step that actually closes the exposure.
Confirm nothing depends on the old value that you're about to break (a running deploy, a scheduled job), this
is the one place "move fast" needs a five second check first.
Then, if you want a clean history, rewrite it, optional, and lower priority than step 1.

Database restore paths.

For a bad migration or an accidental drop, the options in rough order of how much they cost:
Point in time restore from your hosting provider's automated backups, if enabled, DigitalOcean managed
databases and most managed Postgres/MySQL offerings support this; check it's actually turned on before you need
it, not after.
Restore from a manual dump if you have one and it predates the mistake.
Reconstruct from application logs / event stream if neither backup exists, slow, and only works if the data
was durably logged somewhere else first.

If none of these exist, that's a signal for later, not now, see "What would have caught it."

The wrong environment class.

This is its own category because the mechanism is almost always the same three things, and none of them are about
carelessness:
A stale environment variable, a shell session that's been open for days still has DATABASE URL set from
when you were debugging prod earlier, and a command you run now inherits it silently.
A shell that kept a session, an SSH connection or terminal tab you forgot was still authenticated to a
remote host, so a command you typed meaning "local" ran there instead.
A config default that silently resolves to the wrong target, a CLI or ORM that falls back to a "default"
profile/environment when you didn't explicitly pass one.

None of these show up as an error. They show up as the command succeeding, against the wrong thing.

Habits that prevent it, cheaply:
Distinct terminal profiles or prompt colors per environment (
covers this as a machine hygiene habit, not just a debugging one), a red prompt for anything that can reach prod
is a free signal your eyes catch before your fingers commit to a command.
Close the terminal tab when you're done with a prod adjacent task rather than leaving it open "in case." A dead
session can't leak a stale variable into your next command.
For anything destructive, run the read equivalent first against the same target: the SELECT with the identical
WHERE before the DELETE, a dry run flag before the real invocation. If the read comes back with the wrong row
count or the wrong rows entirely, you've caught the wrong environment case before it costs anything
( has the general form of this).

Reviewing what an agent did.

When the failure involves Claude Code (or any agent) having taken the destructive action, "read the diff" is not
enough, a diff shows you the file state, not the sequence of commands that produced it, and it can't show you a
command that ran and then got reverted, or a side effect outside the files it touched (a network call, a database
write, a process it started).

Reconstruct the actual sequence instead:
The session transcript is the ground truth for what ran, in order. Read it, don't summarize in your head it.
If you're using worktrees for agent work (recommended in
), the isolated worktree state is more informative than the diff back
to your main branch, it shows you everything the agent touched, including things it later undid, which a final
diff would hide.
Check for side effects outside version control: did it hit a network endpoint, start a process, write outside the
project directory. The transcript's tool call log is where these show up, not the file diff.
If auto mode or a permission classifier blocked something and the agent worked around it via a different command,
that's worth noticing specifically, it's a sign the task pushed the agent toward exactly the kind of action the
guardrail exists for.

The honest report.

Once you know what happened, tell the people affected quickly, and structure it to be useful rather than to be a
confession:
What happened, one or two sentences, factual, no hedging.
What's affected, which branch, which environment, which data, as concretely as you can state it right now.
What you've already done, rotated the credential, restored the branch, whatever recovery is complete.
What's still open, anything you haven't verified yet, stated as open, not glossed over.

Speed matters more than completeness here. A rough report in the first ten minutes is worth more than a polished
one an hour later, because the people who need to react (rotate their own credentials, stop relying on the branch,
avoid the same migration) need the signal while it's still actionable.

What would have caught it.

Worth a genuinely honest pass, not a self flagellating one, after the immediate fire is out:
Would a scoped credential (short lived, read only, or environment specific) have made this a non event instead of
an incident?
Would have refused the push instead of clobbering it?

Would a dry run or a SELECT first habit have surfaced the wrong environment problem before the destructive
command ran?
Would reading the agent's plan or transcript before it acted have caught this, and if so, was that step skipped
because of time pressure or because the mode in use doesn't require it?

Was a backup or point in time restore actually enabled, or assumed to be?

The answer doesn't have to change anything about how you work solo, a lot of these tradeoffs are legitimately
worth it for the speed on a project where the downside is a few hours of recovery, not a customer incident. The
point of asking is just to know, deliberately, which bet you're making, rather than discovering it was never a bet
at all.

See also.
(./hardening ai generated code/ index.md), reviewing what an AI
wrote, as opposed to what it ran.
(./production access discipline/ index.md), the human side path
into prod that this guide's credential and environment habits feed into.
(./incident response/ index.md), team level process once a debug session
becomes a real incident with more than one person involved.
(./git workflow/ index.md), the broader git practices this page's recovery steps
assume.
(./lessons/L06 reversibility at the keyboard.md), the habits
that make most of this page unnecessary in the first place.


Part 16. Tools.

Dev Tooling Hygiene, Tools.

This is a reference, not a lesson. If you want the argument for why any of this is worth doing, start at
L01. This page exists so that when you're mid task and think
"what was that flag again," you land here instead of re deriving it.

Scope reminder: this page is about what runs on your machine, with what authority, and what that trains into your
fingers. For reviewing what an agent wrote, see./hardening ai generated code/ index.md. For org level agent governance,
see./processes/mcp agent governance/ index.md. For the human path
into production systems, see./production access discipline/ index.md.

Toolbox at a glance.

The core tools, deeply.

Claude Code permission settings and command allowlists.

Six modes exist, and the useful mental model is a spectrum from "ask about everything" to "ask about nothing,"
with the middle occupied by scoped automation rather than a binary toggle:

Six modes, not two, the middle is where the daily driver habit should live.

The mode you want as a daily driver is auto (classifier mediated) or a well configured acceptEdits, not
bypassPermissions. Auto still runs everything without prompting you, but a separate model reviews each action
first and blocks scope escalation, unrecognized infra, or anything that looks like it's following instructions
injected from a file or web page you had Claude read. That's a materially different risk profile than bypass, which
skips the check entirely and is explicitly documented as being for isolated environments only, containers or VMs,
not your daily laptop.

The transferable habit either way is allowlisting specific commands, not disabling the check. In
(project) or (user):

deny always beats allow. ask rules are content scoped, they force a prompt even in auto mode or under
sandboxed auto allow, which is exactly what you want for the handful of commands you never want to run silently
(a force push, a prod deploy script) even when everything else is flowing.

Power move: write the allowlist once per project type (you'll reuse it across most solo repos, see
the skill for scanning your own transcripts to build it),
and put in your user settings, not project settings, Claude Code specifically ignores
set at the project level, precisely so a repo can't grant itself autonomy. That's worth
knowing: it means the "auto mode is on" decision has to be a deliberate choice you made about your own machine, not
something a cloned repo did to you.

Blind spot: protected paths (, shell rc files,
and similar) can never be auto approved for writes in any mode except bypass, and this check runs before your
allow rules are even evaluated. If you've allowlisted something and it's still prompting you, check whether it's
touching a protected path before assuming your config is broken.

Git worktrees.

A worktree gives you a second working directory checked out to a different branch, sharing the same
history, no stashing, no context switching your one directory between "the feature I'm doing" and "the urgent
thing that just came up."

Power move: use a worktree any time you want to let an agent run semi unattended on one branch while you keep
working in the main one, it means an agent going sideways can only make a mess in its own directory, and reviewing
its output means diffing an isolated tree rather than untangling it from your own in flight changes.

Blind spot: worktrees share the same object store. They isolate the working directory, not the
repository, a or a bad can still affect the whole repo.

Git reflog.

Every ref update (commits, resets, checkouts, branch moves) gets recorded locally, so is your undo
button after a bad or an accidental force push:

Power move: this is why "commit early, commit often" is a reversibility play, not a neatness one, an
uncommitted change has nothing for the reflog to catch.

Blind spot: the reflog is local machine only, with an expiry (roughly 90 days for reachable commits, 30 for
unreachable ones), and it does not exist at all on a fresh clone. If you only ever had a commit on a machine you've
since wiped, or the change lived on a remote you never fetched, the reflog can't help you. It's a safety net for
mistakes on this machine, not a backup strategy.

Refuses to force push if the remote ref moved since your last fetch, protecting you from clobbering someone else's.

push (including a past you working from another machine, or an agent that pushed while you weren't looking):

Same keystrokes as, strictly more information. There's no reason to default to plain once this
is in your fingers.

Power move: make it the reflexive spelling of "force push", muscle memory costs nothing to redirect now, and
costs a bad afternoon to redirect later.

Blind spot: running immediately before the push updates your view of the remote and can silently
defeat the protection, the lease check compares against what you last fetched, and a just run fetch may have just
absorbed the very change you were trying to guard against.

Pre commit hooks.

Local hooks that run before a commit lands, lint, format, type check, secret scan. Anything that should never make
it into history at all belongs here rather than in CI, where it's already too late to stop the leak (the secret is
in the pushed history even if the CI job fails after).

Power move: a pre commit hook running Gitleaks is a five minute setup that means a value pasted into the
wrong file gets caught before, not after.

Blind spot: skips these entirely, and it will feel reasonable exactly when you're rushing, which
is precisely when you're most likely to need the hook. It's a legitimate escape hatch for a hook that's wrong or
broken, not a default habit. If you're reaching for it often, the hook is miscalibrated, fix the hook, don't
routine the bypass.

direnv / environment management.

Per project environment variables that load automatically on cd and unload on leaving, instead of a growing pile
of export lines in your shell profile that apply everywhere whether you meant them to or not.

Power move: pair a checked in (documenting the shape) with a gitignored (holding the
actual values) so a fresh clone tells you exactly what it needs without you having to remember.

Blind spot: direnv trusts files by default requiring an explicit, that step exists
because an untrusted can run arbitrary shell on cd. Don't a repo you haven't looked at,
agent generated or otherwise.

Keychains and credential helpers.

OS level secret storage (macOS Keychain, Windows Credential Manager, ) instead of a token
sitting in a plaintext file or a shell history line.

Power move: (or the platform equivalent) means your git host token never has to exist
as a string you can cat.

Blind spot: a credential helper protects the secret at rest, it does nothing about a process reading it and
logging it, or an agent transcript capturing it because you pasted it inline instead of letting the helper supply
it.

Secret scanning.

Gitleaks locally (pre commit or ad hoc), something heavier on a schedule if the repo warrants it, platform push
protection as a backstop:

Power move: for a solo repo, Gitleaks as a pre commit hook plus relying on your git host's push protection is a
reasonable full setup, you don't need TruffleHog's live verification tier or a SaaS scanner until there's a team
or a compliance requirement asking for it.

Blind spot: these scan for patterns (AKIA., private key headers). A secret with no recognizable
shape, an internal API token, a plain password, slides through unless you've added a custom rule for it.

Devcontainers or equivalent.

A checked in environment definition so "works on my machine" doesn't quietly become an undocumented dependency.
Four live options as of 2026, none ranked over the others: (Docker backed, the
default if you're VS Code centric), mise/asdf (lightweight version pinning via a tool versions file, plenty for
a single language stack), Nix flakes (deepest reproducibility, steepest curve), Devbox (Nix's guarantees with a
gentler CLI).

Power move: for most solo repos, a bootstrap section in the README (exact node version, exact global CLIs, the
one env var that has to be set) gets you 90% of the value with none of the tooling overhead. Reach for the heavier
options when you're juggling several stacks at once or the environment needs to be byte for byte reproducible.

Blind spot: a devcontainer or flake documents the environment but doesn't enforce anyone actually uses it, it's
only as good as the habit of opening the repo through it.

Containers/VMs as agent sandboxes.

The sanctioned home for bypassPermissions: an environment where "skip every check" only threatens things you can
throw away. Claude Code's own sandboxed Bash tool (macOS via Seatbelt, no install needed; Linux/WSL2 via
bubblewrap, native Windows isn't supported, so this means running under WSL2) is a separate, lighter weight layer
from full containerization: it restricts filesystem writes to the working directory plus a session temp dir and
requires explicit allowlisting before network access to a new domain, without you needing to stand up Docker at
all.

Power move: if you want to actually run an agent unattended and let it move fast without a check on every
command, do it inside WSL2 or a container/VM with no path back to anything you'd mind losing, a disposable
clone of the repo, not your main working directory.

Blind spot: the sandbox's escape hatch (dangerouslyDisableSandbox) exists for commands that genuinely can't
run sandboxed, but every use of it routes back through the normal permission/classifier flow, so it's not itself
a bypass. Don't confuse "sandbox declined to run this" with "this needs bypass mode", it usually means the command
needs a different scoped exception, not the whole check turned off.

Shell history hygiene.

Anything typed as a literal argument on the command line, a token, a password, lands in or
in plaintext, often synced or backed up without you thinking about it.

Power move: if a command needs a secret, source it from an env var or a credential helper (
substitution, an env file) rather than typing the literal value inline, same number of keystrokes, and the history
line reads instead of the token itself.

Blind spot: history avoidance habits don't help if the secret still shows up in a you cat, an agent
transcript, or a CI log that echoes the environment, see./secrets management/ index.md for the fuller map of where credentials
accumulate.

Dry run flags across common CLIs.

The pattern repeats everywhere once you look for it: before apply, before the real
sync, before, a SELECT with the exact WHERE clause before turning it into a
DELETE.

Power move: treat "is there a preview flag" as a reflex question before any command with rm, drop,
delete, force, or overwrite energy, it costs one extra invocation and tells you the blast radius before
you're committed to it.

Blind spot: a dry run only validates the command as written, if the real invocation differs (a variable
substitution that resolves differently, a LIMIT you forgot to carry over), the preview told you nothing about
what actually ran.

Choosing under pressure.

"I need to do something destructive right now, what's the sanctioned sequence?"

Same sequence whether it's a DB delete, a force push, or an agent running unattended, preview, scope, confirm the fallback exists, act, verify.

Concretely, in order:
Is there a preview flag? Use it. Read the output, don't just check it ran.
Can you scope it down first? Run the SELECT before the DELETE, the before the force push, the
before the real rsync.
Does a reversible fallback already exist? A commit to reflog back to, a branch you haven't touched, a backup
that isn't sitting on the same machine you're about to run the command on.
Act.
Verify, not "it should have worked," but the specific thing you'd tell someone else you checked. See
L07.

If any of steps 1 3 come back empty handed (no preview, no way to scope it, no fallback), that's the signal to slow
down for real, not because the command is scary, but because you have no way back from it if you're wrong.

Setup that pays rent.

Concrete, one time configuration for Ben's actual stack, Claude Code, a DigitalOcean droplet, Cloudflare tunnels,
Tailscale, git worktrees, pnpm.

1. User level Claude Code settings, auto mode as default, scoped allowlist, hard
denies on the handful of commands that should always prompt regardless of mode:

( has to live here, user settings, not in a project's, which Claude
Code ignores specifically to stop a repo from granting itself autonomy.)

2. Worktree as the default for anything agent driven. Before letting Claude Code run a multi step change
semi unattended, point the session at that directory. Costs one
command; means a runaway agent's blast radius is a directory you can delete, not your main tree. See./git workflow/ index.md for the fuller branching workflow this slots into.

3. Gitleaks pre commit hook, once per repo:

4. Scoped non prod credentials as the default. For the droplet and any Cloudflare tunneled service: local dev
points at a non production database/API by default, so the accident case (a leaked local, an agent reading
the wrong file) is boring instead of load bearing. The habit: a project's default should never
resolve to prod without a deliberate, separate step to point it there. See./secrets management/ index.md for the deeper treatment of where creds
accumulate and how to scan for them, and L04 for the "make
prod credentials something you cannot casually possess" framing.

5. Tailscale/tunnel access stays separate from prod SSH keys. Tailscale and a Cloudflare tunnel get you network
reach to the droplet; they shouldn't also be the thing that hands you a standing prod credential. Keep the key
that lets you SSH in distinct from anything a tunnel or a script might have cached, so "my laptop can reach the
droplet" and "my laptop can destroy what's on the droplet" stay two different facts. See
L03 for the blast radius framing this comes from.

None of this is a demand to slow down, it's front loading a few minutes of setup so the fast path and the safe
path are the same path, which is the whole argument of this guide.

See also./lessons/L01 hygiene is an economic argument.md, why this
is an economic argument, not a moral one./lessons/L02 the yolo catalogue.md, the full family of skip the check
affordances and their scoped substitutes./lessons/L05 agentic workflow hygiene.md, permission modes, sandboxing,
and reviewing an agent's actions./lessons/L06 reversibility at the keyboard.md, reversibility as
a speed feature, in depth./hardening ai generated code/ index.md, reviewing what an agent
produced, distinct from what authority it ran with./processes/mcp agent governance/ index.md, governing agents at
the org level, distinct from personal habits./production access discipline/ index.md, the human path into
production systems./secrets management/ index.md, where credentials accumulate and how to
manage them systematically./git workflow/ index.md, the branching and worktree workflow this setup slots into./environments/ index.md, environment separation beyond the single machine scope
of this guide


Part 17. Dictionary.

Dev Tooling Hygiene, Dictionary.

Terms for the daily tooling habits of one engineer at the keyboard: what runs on your machine, with what
authority, and what that trains into your fingers. For the economic argument these terms serve, see
the lessons, start with
L01 if a term here feels disconnected from a "why."

This is not the reviewing AI output guide (that's hardening ai generated code),
not org level agent governance (that's mcp agent governance), and not
the human path into production (that's production access discipline).
This is the keyboard level layer underneath all three.

Habits & hygiene concepts.

Blast radius.

The set of things a given action, credential, or compromised machine could destroy or expose, independent of how
likely that outcome feels in the moment. It's FOR reframing "is this safe" (a feelings question) into "what's the
worst this can reach" (a scope question). People get wrong: judging blast radius by intent ("I'm just testing")
instead of by what the tool is actually authorized to touch.

Bypass dependent workflow.

A dev workflow that only moves at full speed when a skip permission flag (agent bypass,
disabled TLS checks) is active, remove the flag and the workflow stalls because no scoped substitute was ever
built. It's FOR naming the failure mode this whole guide defends against: the habit that collapses on cutover. The
mistake is treating the slowdown as the cost, the real cost is the workflow never learning to run without the
flag at all.

Cutover cost.

The one time tax paid when a bypass shaped habit meets an environment that doesn't allow the bypass, a new job, a
compliance audit, a shared production system. It's FOR the guide's central economic claim: scoped habits transfer
for free, bypass habits get rebuilt under deadline pressure at the worst possible time. See
L01 and L09.
Get wrong: assuming the cutover is far off enough not to matter, it arrives the day someone else has to trust your
process, which can be sooner than a new job.

Definition of done (personal).

A concrete, evidence based bar an engineer holds themselves to before calling something finished, not "should
work" but "I ran it and read the specific output I claimed to check." FOR making verification a reflex instead of a
step you remember only under review. See L07. Mistake: satisfying the
first clause of a claim (build passed) and silently dropping the second (I hit the endpoint), a definition of done
is only as strong as its least checked clause.

Habit compounding.

The idea that small daily tooling choices accumulate into either a transferable skill set or a load bearing crutch,
and which one happens is invisible day to day. FOR explaining why this guide cares about mundane repeated actions
(which flag you reach for) rather than one off decisions. Mistake: judging a single instance of a bypass ("just
this once") in isolation instead of as a rep that trains the reflex.

Irreversibility axis.

The one property of an action worth spending ceremony on, can this be undone cheaply, or not, as opposed to how
careful or risky the action feels. FOR sorting where hygiene effort actually belongs: a git commit on a branch is
reversible and cheap to skip carefully around; a against prod is not, regardless of how routine it
feels once you've done it ten times. Get wrong: spending ceremony on scary looking but reversible actions while
skating past boring looking but irreversible ones.

Non moralizing hygiene.

The framing this whole guide insists on: habits are recommended because they're cheap now and expensive later, not
because skipping them is careless or lazy. FOR keeping fast solo work legitimate while still making a case for
specific habits. Mistake: reading any hygiene guide as an implicit judgment on current speed, speed is the point,
not the problem; unrecoverable speed is.

Scoped approval.

Granting a tool or process permission to do a specific, named thing (this command, this path, this credential) as
opposed to granting blanket trust and hoping nothing goes wrong. FOR being the substitute this guide keeps
returning to whenever it argues against a bypass, same keystrokes today, transfers cleanly tomorrow. See
allowlisting.

Local environment & machine trust.

Agent transcript.

The saved record of everything an agentic tool read, wrote, and ran during a session, increasingly treated as a
sensitive data location in its own right, since it can contain file contents, command output, and credentials the
agent happened to encounter. FOR knowing that "the agent read it" is not neutral, it's now sitting in a log
somewhere. Get wrong: assuming transcripts are ephemeral scratch space with no retention implications.

Blast radius null design.

Structuring a local machine so that nothing it can do is unrecoverable, no standing prod creds, no direct prod
write path, backups it can't reach. FOR the target state L03
argues for: not "secure the laptop" (open ended) but "make the laptop's worst day survivable" (checkable). Mistake:
treating this as an all or nothing security posture instead of a short list of specific things to not have locally.

Cloudflare tunnel.

A outbound only connection from a local machine or droplet to Cloudflare's edge that exposes a service to the
internet without opening an inbound port. FOR Ben's real setup, it's genuinely useful, but it means "my laptop's
network reach" extends further than the local Wi Fi, which changes what "local machine compromised" can mean. Get
wrong: assuming a tunnel is only as reachable as the network it's typed into.

Daemon (background process).

Software running continuously in the background of a dev machine, independent of any terminal window, file
watchers, sync clients, local servers, agent supervisors. FOR remembering the machine's actual attack surface is
everything currently running, not just what's in the active shell. Mistake: auditing "what I'm doing right now"
while ignoring the five things quietly running from last week.

Dev container (isolation sense).

A containerized workspace (Docker backed, e.g. via a ) that scopes what a process, human driven or agent driven, can see and touch, distinct from its use for reproducibility (see
Reproducibility). FOR being one of the concrete places Anthropic's own docs recommend running a
bypass permission agent session, precisely because the blast radius is contained. Get wrong: conflating "I use dev
containers for consistent tooling" with "I use dev containers to contain an unattended agent", same tool, different
job.

Distinct terminal profile.

A separate shell profile/session (different env vars, different loaded credentials) used to keep, e.g., droplet admin
work visually and functionally apart from everyday project work. FOR a cheap move from
L03: making it hard to fat finger a production command into the
wrong window because the wrong window doesn't have the creds loaded at all. Mistake: relying on remembering which
window is which instead of making the window incapable of the mistake.

Droplet.

A DigitalOcean virtual machine, in Ben's setup, an always on host running services outside the laptop. FOR being
the recurring concrete example this guide uses for "a real environment with real blast radius," since it holds
running services and (potentially) credentials distinct from the laptop. See SSH direct to prod.

Environment (as applied to a laptop).

Any place code runs with installed software, live processes, network reach, and accumulated credentials, a
category that includes a personal laptop, not just servers and CI. FOR the reframe
L03 is built on: a laptop is an environment with zero change
control and zero monitoring, which is a fact about it, not an opinion. Mistake: treating "environment" as a word
that only applies to things with a hostname.

Local network reach.

What a machine can actually talk to, not bounded by "this laptop is on my home Wi Fi" once Tailscale, tunnels, or
SSH keys are in the picture. FOR correcting the intuitive but wrong assumption that a personal laptop's blast radius
stops at the local subnet. Get wrong: sizing risk by physical location of the device rather than by what it's
network connected to.

Tailscale.

A mesh VPN (WireGuard based) that puts machines on a private overlay network reachable from anywhere, used in Ben's
setup to reach the droplet and other devices directly. FOR illustrating that "my laptop" and "my droplet" are, from
a reachability standpoint, effectively one network, a compromised laptop can often reach the droplet as if local.
Mistake: assuming VPN membership is symmetric risk free just because it's convenient.

Credentials on a dev machine.

Allowlisting.

Explicitly naming what's allowed (a command pattern, a file path, a domain) rather than disabling the check that
would otherwise block everything. FOR being the mechanism this whole guide prefers over "turn the check off", see
permissions.allow. Mistake: treating allowlisting as more
friction than a blanket bypass, in practice a well built allowlist covers the 20 commands you actually run and
never prompts for them again.

Browser session store.

The place a browser keeps logged in session cookies and tokens for every site you've authenticated to, sitting on
disk as a plain local file. FOR being one of the quieter credential accumulation spots, nobody thinks of "my
browser profile" as a secrets store, but it functions as one. Get wrong: scanning files diligently while a
browser profile with live session cookies sits unreviewed.

CI log echo.

The failure mode where a CI job prints an environment variable to its logs, intentionally via a debug line, or
accidentally via a tool that dumps its full env on error. FOR knowing that "it's just in CI, not on my machine" is
not actually a boundary once logs are retained and readable. Mistake: assuming secrets are safe by virtue of living
in env vars rather than files, env vars still print.

Cloud CLI config directory.

Local directories (e.g., an AWS or GCP CLI's config folder) where cloud provider credentials get cached after
login/configure commands, often with long lived tokens. FOR recognizing that "I authenticated once months ago"
means a live credential has been sitting on disk since. Get wrong: treating CLI login as a one time convenience
with no ongoing custody obligation.

Credential possession (minimizing).

The habit of arranging things so that you simply do not hold a long lived production credential on your machine at
all, rather than holding one carefully. FOR being one of the two carrying habits in
L04: the safest secret is the one you never had to protect
because it didn't exist yet when you needed it (see on demand credential).
Mistake: optimizing for "store it more carefully" when the cheaper move is "don't store it at all."

Default to non production.

Configuring new projects so the default, no extra thought credential in reach is a non production one, dev
database, sandbox API key, so an accidental commit or a wrong window mistake lands somewhere boring. FOR being the
other carrying habit from L04: the goal is making the common
accident harmless, not eliminating all possible accidents. Mistake: securing the production credential heavily while
leaving it as the path of least resistance default that gets reached for out of habit.

file (accidental commit).

A local file holding environment variables, including secrets, that's meant to stay untracked but gets committed
because a entry was missing or a swept it in. FOR being the single most common way a
personal repo secret ends up in git history. Mistake: relying on remembering to exclude it manually instead of
having it excluded by default in every new project's ignore file.

Editor/IDE state.

Workspace settings, recently opened file lists, and extension caches an editor persists locally, occasionally
including pasted snippets, connection strings typed into a debug config, or credentials saved to "remember" a
database connection. FOR being an overlooked accumulation point precisely because it doesn't look like a secrets
store. Get wrong: assuming only files you intentionally saved can hold sensitive content.

Gitleaks.

An open source secret scanner commonly run as a pre commit hook, a CI step, or a full git history scan; fast, and
good at catching the common commit time accident. FOR the first, cheapest layer of the scanning norm covered in
L04. Mistake: treating a single scanner as full coverage, see layered scanning.

GitHub push protection.

Platform native scanning that can block a outright when it contains a recognized secret pattern, before
the secret ever lands in the remote history. FOR being a useful backstop layer, though its availability across all
repo tiers vs. GitHub Advanced Security tiers wasn't independently confirmed here, treat exact default on status
as something to check for your account rather than assume.

GitGuardian / Spectral.

SaaS layer secret scanning services often used for org wide or scheduled deeper coverage, layered on top of
local/pre commit tools. FOR being the "someone is watching continuously" layer in a mature setup, distinct from the
fast local check. Mistake: adopting a SaaS scanner as a replacement for local scanning rather than as an addition, the local one is what stops the commit before it happens.

Layered scanning.

The pattern of running more than one secret detection tool at different points, fast local scan pre commit, deeper
verified scan on a schedule, platform push protection as backstop, rather than relying on a single check. FOR
being the honest current norm per L04, scaled down
sensibly for solo repos (a local Gitleaks hook alone is a reasonable solo project floor; the SaaS layer is a
team scale addition). Get wrong: assuming one good tool is equivalent to layered coverage.

On demand credential (just in time).

A credential issued for a short window, tied to a specific action, rather than a standing key that sits on disk
indefinitely. FOR being the shape L10 argues should out compete a
file on convenience, not just on safety, if the easy path issues a scoped 15 minute token faster than typing a
stored password, nobody reaches for the stored password. Mistake: assuming on demand credentials are inherently
slower than standing ones, a well built one is often faster.

Shell history file.

The persisted record (, PowerShell's history file) of every command a shell has run,
which can capture secrets typed inline (, a curl with an API key in the URL). FOR being an
accumulation point that's easy to forget because it's not a file you ever open on purpose. Mistake: assuming a
command's secret exposure ends when the terminal closes.

TruffleHog.

An open source secret scanner notable for verifier modules that make a live call to confirm whether a found
credential is actually still active, cutting down false positive noise from expired or rotated secrets. FOR being
the "deeper confidence" layer named in L04, typically run on
a schedule rather than on every commit. Get wrong: running it as the only scanner and skipping the fast local one, verification calls are slower, not meant for pre commit.

Agentic workflow & permissions.

acceptEdits (Edit automatically mode).

A Claude Code permission mode that auto approves file edits and common in working directory filesystem commands
(mkdir, mv, rm, etc.) but still prompts for everything else, including any write to a
protected path. FOR the middle rung between manual approval and full autonomy, genuinely
useful, not a bypass. Mistake: assuming "auto accept edits" means "auto accept everything", it doesn't touch
protected paths or non filesystem commands.

allow / deny / ask rules.

Named permissions.allow, permissions.deny, and permissions.ask arrays in a Claude Code settings.json,
supporting exact match and wildcard patterns (e.g., ) to scope exactly what an
agent may do without a check. FOR the concrete allowlisting mechanism this guide keeps pointing to instead of a
bypass flag. Rule to know: deny always beats allow, and these apply in every permission mode including bypass, allow rules just become moot there since everything's already approved.

Auto mode.

A Claude Code permission mode  where actions run without prompting, but a separate classifier model
reviews each one first and blocks anything that escalates scope, targets unrecognized infra, or looks
prompt injected from content Claude read. FOR being the actual 2026 answer to "I want speed without bypass", a
named, documented middle ground, not the same thing as bypassPermissions. Falls back to prompting after repeated
blocks in a session. Get wrong: treating any always runs without asking mode as "the yolo mode", auto mode has a
live safety layer bypass mode doesn't.

Bypass permissions (bypassPermissions / ).

The Claude Code mode that skips nearly all permission checks, including protected path writes. Its two invocation
forms are documented as literally equivalent. Anthropic's own docs say to only run it in an isolated container or
VM without internet access, not as a daily driver on a normal machine. FOR being the concrete "modern yolo" this
guide's source teaching is about. Even here, an explicit style circuit breaker and org required MCP
approvals still fire. Mistake: reaching for this because Auto mode isn't available in your context, without
checking whether a narrower allowlist would cover the actual friction.

Classifier mediated permission.

A permission check performed by a second model reviewing a proposed action for scope escalation or injected intent,
rather than a static rule table. FOR describing the mechanism behind Auto mode precisely, since it's
qualitatively different from either a hardcoded allowlist or no check at all. Get wrong: assuming a classifier check
is equivalent in strength to a human reviewing every action, it's a real safety net, not a substitute for judgment
on irreversible operations.

dontAsk mode.

A Claude Code permission mode built for locked down CI: auto denies anything not covered by an explicit allow rule,
the built in read only set, or a pre approved hook. Never appears in the normal mode cycling shortcut; set
explicitly. FOR knowing there's a mode designed for "run unattended but fail closed" distinct from bypass's "run
unattended and fail open." Mistake: conflating this with bypass mode, behaviorally they're near opposites on what
happens to an unrecognized action.

Isolated worktree (agent review context).

A separate git worktree checked out purely to review what an agent actually did, running its result, not just
reading its diff. FOR the review habit L05 pushes: a diff shows
intended changes, but running the agent's actual output in an isolated tree catches side effects a diff review
misses. See git worktree for the general mechanism.

Manual mode.

The Claude Code baseline permission mode: reads happen freely, everything else prompts. FOR being the
actual default a fresh session starts in, and the reference point every other mode is a deliberate loosening of.
Mistake: thinking of "manual" as the unusual, cautious choice, it's the starting state, not an add on.

Plan mode.

A Claude Code permission mode for read only investigation: Claude can explore and reason but writes/edits are
blocked until you approve a plan, at which point you choose how execution proceeds. FOR separating "let it think and
propose" from "let it act." Caveat: in sessions where bypass is available, plan mode's blocks are enforced by
instruction, not by a hard technical wall, worth knowing if plan mode is your only guardrail in such a session.

Protected path.

A fixed set of sensitive directories and files (, shell rc files, and similar) that cannot be auto approved for writes in any mode except bypass, and critically, that
permissions.allow rules cannot override, because the protected path check runs before allow rule evaluation. FOR
understanding why an allowlist alone doesn't fully open a workflow up, some things stay gated no matter what you
allow, which is itself evidence of where the real risk is judged to live.

Sandbox (Claude Code).

A separate isolation layer from permission modes: a sandboxed Bash tool (macOS via Seatbelt, Linux/WSL2 via
bubblewrap+socat) that by default only allows writes inside the working directory and session temp dir, and
requires explicit domain allowlisting for network access. FOR being a distinct axis from "does this prompt me", sandboxing is "can this reach outside its box regardless." Get wrong: treating permission mode and sandboxing as the
same control, a sandboxed command can still be auto approved, and an unsandboxed one can still prompt every time.

escape hatch.

A specific per command retry path where a sandbox incompatible command can be re run outside the sandbox, which then goes through the normal permission/classifier flow rather than
skipping checks outright, and can be fully disabled at the project level via strict sandbox mode. FOR knowing that
"couldn't run in the sandbox" isn't automatically "ran with no oversight", it drops back to whatever permission
mode is active. Mistake: assuming the escape hatch is itself a bypass, it isn't, it's a re routing.

WSL2 (as a sandbox requirement).

The Windows Subsystem for Linux, required on Windows for Claude Code's native sandboxing (bubblewrap based)
since Windows has no native equivalent. FOR being the concrete, current answer to "how do I get sandboxing on
Windows", relevant directly to Ben's OS. Mistake: assuming sandboxing "just works" cross platform the way
permission modes do, the isolation layer has an OS specific dependency.

Version control safety.

(plain).

A git flag that overwrites a remote branch's history unconditionally, with no check on whether the remote moved
since you last looked. FOR being the version of force push with zero safety net, contrast with
( force with lease). Mistake: reaching for plain out of habit when the
scoped version costs the same keystrokes and catches the one failure mode that actually bites teams.

A git flag that refuses to force push if the remote ref has moved since your last fetch, protecting against.

silently clobbering someone else's push. FOR being the scoped substitute for plain at identical speed, see L02. Honest caveat: running immediately before the push
updates your view of "what the remote looks like," which can silently defeat the protection, the lease is only as
good as when you last checked.

Deletes untracked files and directories from the working tree with no recovery path, not reflog recoverable since.

the files were never committed. FOR being one of the operations Claude Code's auto mode blocks by default, which is
itself a useful signal for which git operations engineers most reliably regret. See
L06.

Discards uncommitted changes and moves the branch pointer, losing working tree edits that were never committed (and.

therefore aren't in the reflog). FOR being another of the operations Claude Code's auto mode blocks by default for
the same reason humans regret it, irreversible loss of work that was never checkpointed.

A git flag that skips pre commit and pre push hooks for a single commit or push. FOR being a legitimate, current.

escape hatch, sometimes a hook is wrong and skipping it once is correct, but one that converts "this hook always
runs" into "this hook runs unless I remember it's inconvenient," which is exactly the reflex training pattern this
guide flags. See L02.

Reflog.

Git's local log of where branch tips and HEAD have pointed over time, letting you recover a commit after a bad
reset or force push as long as it's still within the reflog's expiry window (roughly 90 days for reachable commits,
30 for unreachable ones). FOR being the practical safety net behind "just commit, you can always get back to this", but it's local machine only and useless after a fresh clone or on a machine that never had the commit. See
L06.

Worktree (recovery/experiment use).

A second working directory attached to the same git repository, letting you check out another branch or run an
experiment without disturbing your primary working tree. FOR being a cheap reversibility move, "try this in a
worktree" costs nothing to abandon, unlike committing an experiment directly on your main branch and needing to
untangle it later. Cross reference: git workflow covers the general worktree mechanics
this guide assumes.

Reversibility & recovery.

Branching (even solo).

Making a branch for work in progress even on a project with no other collaborators, so the main branch stays a
known good state you can always return to. FOR being one of the cheapest reversibility habits there is, the cost
is one command, the benefit is a fallback that costs nothing until you need it. See
L06.

Commit early (as a recovery mechanism).

Committing work in progress frequently enough that the reflog and history actually have something recent to recover
to, rather than working for hours uncommitted. FOR making the reflog's protection real, an uncommitted change has
no reflog entry to fall back on. Mistake: treating "commit early" as a style preference rather than the thing that
makes recovery possible at all.

Dry run.

Executing a command in a mode that reports what it would do without doing it, used to sanity check a destructive
or bulk operation before the real invocation. FOR being a nearly free reversibility move: a dry run costs a second
command, a wrong bulk operation costs an afternoon. Mistake: skipping the dry run specifically on the operations
that feel "routine by now", familiarity is exactly when the check gets skipped and exactly when a typo slips
through unnoticed.

LIMIT before trusting a predicate.

Adding a LIMIT clause to a query while validating a WHERE condition, so an overly broad predicate returns a
handful of rows to eyeball instead of the whole table. FOR being a concrete version of "check before you commit to
scope" specific to database work, pairs with the SELECT before DELETE habit below.

SELECT before DELETE.

Running a SELECT with the exact same WHERE clause you're about to use in a DELETE (or UPDATE), reading the
row count and a few sample rows, and only then converting it to the destructive statement. FOR being the single
most concrete habit in this guide, "be careful with deletes" is not actionable, running the equivalent SELECT
first is. See L06.

Verification & definition of done.

Confident summary (AI generated).

A fluent, plausible sounding description of what happened, produced by an agent, that is not distinguishable on its
face from a summary backed by actual verification. FOR being the specific new failure mode
L07 is built around, the danger isn't that agents lie, it's that a
correct sounding claim and a verified claim read identically until you check. Mistake: trusting fluency as a proxy
for accuracy.

Evidence you could show someone else.

The bar the verification habit sets: not "I believe it works" but "here is the specific output that shows it
works," concrete enough to hand to another engineer. FOR turning "definition of done" from a vague standard into a
checkable one. Get wrong: internal confidence ("I'm pretty sure") standing in for an artifact (a passing test
output, a logged response body) that a teammate could independently look at.

"It should work".

The phrase that precedes most incidents, a claim based on reasoning about the code rather than on having run it
and observed the result. FOR being the specific red flag phrase L07 uses
to name the failure it's defending against. Mistake: treating "should" claims as equivalent to "did" claims because
the reasoning behind them felt solid.

Specific box checked.

The discipline of verifying the exact claim made, not a nearby one, "the build passed and I hit the endpoint
and saw the field in the response," not just the first clause. FOR catching the common shortcut where a multi part
claim gets partially verified and reported as fully verified. Get wrong: stopping verification at the first
passing check when the actual claim had two or three parts.

Reproducibility.

The Microsoft authored spec file defining a containerized dev environment, tooling, extensions, base image.

consumed natively by VS Code and GitHub Codespaces. FOR being the reproducibility flavored use of dev containers
(distinct from the isolation use, see Dev container): the point here is "everyone
gets the identical toolchain," not "the agent is contained." Norm: this is the default choice when a team is
already on VS Code/Codespaces.

asdf.

A CLI tool version manager predating mise, using per project version files to pin language/tool versions. FOR
being named alongside mise as the lightweight end of the reproducibility spectrum, good for simple, mostly
single language stacks, not full OS level isolation. See Reproducibility
overview.

Devbox.

A wrapper around Nix that exposes a simpler CLI  for teams who want Nix's reproducibility guarantees
without learning the Nix language directly. FOR sitting between mise style lightweight version pinning and raw Nix
flakes on the effort/depth spectrum. No single winner is claimed among the four current approaches, this is a
fit to context choice.

Lockfile (committed).

A generated file (e.g. a pnpm lockfile) pinning the exact resolved version of every dependency, committed to the
repo rather than left to float. FOR being the cheapest, most universal reproducibility habit in this whole
dictionary, near zero cost, and the direct fix for "works on my machine" caused by two machines resolving different
transitive versions. See pnpm.

mise.

A tool version manager (successor ish to asdf in current use) that pins language/tool versions per project via a
config file, without providing full OS level isolation. FOR being the lean end of the reproducibility spectrum, right sized for a simple, mostly single language stack rather than a polyglot or libc sensitive one.

Nix flakes.

A reproducibility approach that pins dependencies down to the libc level via the Nix package manager's flake
format, the deepest guarantee of the four current approaches, at the cost of a steep learning curve. FOR being the
right tool when byte for byte reproducibility genuinely matters (e.g. numerically sensitive builds), not a default
recommendation for a typical web project.

Pinned tool version.

Specifying an exact version of a CLI or runtime (not "latest," not "whatever's on this machine") so a script or
build behaves identically regardless of who or what ran it last. FOR being the direct fix to the "year old global
CLI" flavor of works on my machine bugs. Mistake: pinning the project's dependencies carefully while leaving the
tool that installs them unpinned.

README bootstrap section.

A plain setup section in a repo's README listing the exact commands to get from clone to running, no tool beyond
markdown required. FOR the guide's honest floor: for a solo project, a good bootstrap README is often genuinely
enough, and reaching for Nix or devcontainers before you need them is its own kind of overhead. See
L08.

"Works on my machine".

The classic complaint that actually describes an undocumented dependency: a specific node version, a globally
installed CLI, an env var that only exists in one shell profile. FOR reframing a joke into a diagnosis, the fix is
never "be more careful," it's "make the dependency explicit and committed." See
L08.

Team norms & policy.

Break glass path.

A documented, logged way to bypass a normal control in a genuine emergency, distinct from quietly routing around
a control because it's inconvenient. FOR L10's point that break glass paths
should exist and be visible, not be pretended away, because pretending they don't exist just pushes the same need
underground without the logging. Mistake: treating "we have no exceptions" as safer than "we have one documented,
logged exception path", the undocumented version still happens, just invisibly.

Control people route around.

Any policy or gate that's technically in place but that engineers have learned to work past because the safe path
is slower than the unsafe one. FOR L10's central warning: a routed around
control is worse than no control, because it manufactures the appearance of safety while behavior quietly drifts
underground where no one can see it. Get wrong: measuring control effectiveness by "is it configured" rather than
"do people actually use the intended path."

Load bearing vs. preference (control).

The distinction between a rule that exists because a real failure mode requires it, and a rule that exists because
someone prefers it that way, and the discipline of telling your team explicitly which is which. FOR
L10's guidance that unlabeled rules get treated as equally negotiable, so
the ones that actually matter get eroded along with the ones that don't.

Productive disagreement (with a control).

Arguing against a specific guardrail by naming the risk it protects, proposing a cheaper way to address that same
risk, and accepting the answer if it's still "no", as opposed to silently working around the control instead. FOR
L09's second half: disagreeing openly preserves both trust
and the evidence needed to actually fix a miscalibrated control later; routing around it quietly destroys both.

Ranking battles by irreversibility.

Prioritizing which controls to fight for or enforce strictly based on how unrecoverable the failure mode is, not on
how visible or annoying the control feels. FOR L10's guidance on not
becoming "process police" over everything equally, spend enforcement energy where an actual mistake can't be
undone.

Safe path as fast path.

The design goal for team wide tooling standards: the compliant way to do something should be the quickest way,
not merely the approved way, so nobody has to choose between speed and safety. FOR
L10's core design principle, an on demand credential that's faster to
grab than typing a stored password wins by default; a slower but safer path has to be actively chosen against
convenience, which means it eventually won't be.

Standing database credential.

A long lived, always valid credential to a production database kept somewhere reachable at will, as opposed to one
issued on demand for a bounded task. FOR being the concrete example named directly in this guide's source teaching
("if your creds to prod db is sitting on your machine, red flag"), not because a static credential is inherently
evil, but because its mere existence is a standing blast radius liability regardless of how carefully it's used.

SSH direct to prod.

Connecting to a production server's shell directly over SSH as the normal way to make a change or investigate an
issue, rather than through a scoped, logged access path. FOR being the other concrete example from this guide's
source teaching, and the subject the cutover moment in
L09 is built around, it's fine on a solo droplet you own
outright; the habit becomes the liability the day you join a team where that path doesn't exist. See
production access discipline for the human process side of this.

Related guides.
hardening ai generated code, reviewing what an agent wrote, not how it was allowed to write it.
mcp agent governance, governing agents at an org level, not a single keyboard.
production access discipline, the human path into production once the direct SSH habit is retired.
secrets management, the systems side of credential handling; this guide covers where they accumulate on your machine.
git workflow, the general worktree, branch, and history mechanics this guide assumes.
environments, environment concepts beyond "my laptop is one too."
occupational hazards, the rule catalogue this guide's habits feed into.
