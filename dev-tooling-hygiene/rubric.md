# Rubric — Dev Tooling Hygiene

Ten levels, matched to the [ten rungs](./concepts.md). Each level names what you can do unaided,
what you can't do yet, and the **behavioural observable** — the thing someone watching your terminal
for a week would actually notice. Levels are about habits, not knowledge; you can read every rung of
this guide and still be at level 2, because the artifact of this guide is what your fingers do by
default.

Upper levels are deliberately *not* "enforces more rules." They're about setting norms other people
can live inside without becoming the person everyone routes around.

---

## Level 1 — Aware of the cost model

**Can do unaided:** State why hygiene is an economic rather than a moral argument — that certain
habits are cheap now and expensive at the cutover. Name the fastest things in your own workflow that
a real org would not permit.

**Cannot yet:** Distinguish reliably between fast-and-reversible (fine, do more of it) and
fast-and-irreversible (the only category that needs ceremony). Still sorts actions by how careful
they *feel*.

**Observable:** Can answer "what would break if you had to stop using that flag tomorrow?" without
getting defensive about it.

## Level 2 — Recognizes the YOLO family

**Can do unaided:** Spot the shared shape across skip-permission modes, `--force`, `--no-verify`,
disabled TLS verification, reflexive `sudo`, `--yes` on destructive CLIs, and `curl | sh` — each
converts a narrow question into a blanket answer. Name the specific failure each one enables.

**Cannot yet:** Consistently reach for the scoped substitute in the moment; still knows the
substitute exists but types the blunt one under time pressure.

**Observable:** Uses `--force-with-lease` at least sometimes, and can state the caveat that fetching
right before it defeats the protection.

## Level 3 — Treats the local machine as an environment

**Can do unaided:** Enumerate what on your machine has reach into anything that matters — SSH keys,
Tailscale ACLs, tunnel configs, saved DB clients, cloud CLI sessions — and describe the blast radius
of that machine being wrong.

**Cannot yet:** Actively shrink that radius; the inventory exists but nothing has been separated,
scoped down, or moved behind a deliberate act.

**Observable:** Doesn't leave a production-capable client open by default, and can tell you which
terminal tab is which without checking.

## Level 4 — Credentials are scoped by default

**Can do unaided:** Keep dev/staging credentials in project `.env` files and production ones out of
casual possession — fetched on demand, short-lived. Run a pre-commit secret scanner on any repo with
a remote. Knows the standard leak sites: shell history, committed `.env`, cloud CLI config dirs,
editor state, CI logs, agent transcripts.

**Cannot yet:** Design credential flow for anyone else; still handles their own machine well but
hasn't made the safe path the default for a shared repo.

**Observable:** The accident case is boring — a leaked local credential means a dev database, not a
customer one.

## Level 5 — Runs agents on scoped authority

**Can do unaided:** State which permission mode a session is actually in and why. Add explicit
allow/deny/ask rules instead of reaching for a blanket bypass. Use worktrees to isolate agent runs.
Knows bypass belongs in a container or VM, and that Auto mode's classifier is a different thing from
skipping checks entirely. Reviews what an agent *did*, not only the diff it produced.

**Cannot yet:** Reason about agent authority at the level of a shared repo or org policy — that's the
[processes](../processes/_index.md) guide's territory.

**Observable:** The allowlist grows over time. Prompts get rarer *because rules accumulated*, not
because prompting got turned off.

## Level 6 — Undo reflex is built before it's needed

**Can do unaided:** Branch by default even solo, commit early enough that the reflog has something to
recover to, run the `SELECT` with the identical `WHERE` before converting it to a `DELETE`, reach for
`--dry-run` first. Can state the reflog's real limits — local-only, and it expires.

**Cannot yet:** Consistently apply the same reflexivity to non-git destructive surfaces (infra
teardown, bulk API calls, migration rollbacks) where the undo path is less obvious.

**Observable:** Mistakes cost seconds, not evenings — and consequently more experiments get tried.

## Level 7 — Never claims done without evidence

**Can do unaided:** Hold a personal definition of done that requires an output actually looked at.
Distinguishes "the build passed" from "I hit the endpoint and saw the field." Treats an agent's
confident summary as a claim to check, not a result.

**Cannot yet:** Extend the standard to work you didn't do yourself — reviewing someone else's "done"
with the same rigor without it reading as distrust.

**Observable:** When asked "did you verify it?", produces the actual command and output rather than a
restatement of intent.

## Level 8 — Environments are artifacts, not tribal knowledge

**Can do unaided:** Make a fresh clone runnable from one documented command. Commit lockfiles, pin
tool versions, keep linter/formatter/editor/agent config in the repo rather than the user profile.
Choose between mise/asdf, devcontainers, and Nix-family tooling by stack rather than by fashion, and
say honestly when a README bootstrap section is enough.

**Cannot yet:** Migrate an existing team off a drifted, undocumented environment — the greenfield
case is solved, the retrofit isn't.

**Observable:** Rebuilding the machine or the droplet is an afternoon, not an archaeology project.

## Level 9 — Habits survive contact with policy

**Can do unaided:** Join an org with real controls and lose almost no velocity, because the loop was
already built on scoped approvals and reversible steps. Can classify each personal habit as
transfers / doesn't. Disagrees with a control by naming the risk it protects, proposing a cheaper
alternative, and accepting no.

**Cannot yet:** Set the norms themselves; still operating well *inside* someone else's system rather
than designing one.

**Observable:** Raises the risk out loud — "this path lets me do X unreviewed, is that intended?" —
rather than quietly using it or quietly avoiding it.

## Level 10 — Sets norms people don't route around

**Can do unaided:** Design tooling defaults for a team where the compliant path is the *fast* path —
on-demand credentials that beat a `.env` on convenience, allowlists covering the commands people
actually run, bootstrap scripts that install the hooks. Ranks battles by irreversibility and says
plainly which controls are load-bearing and which are preference. Keeps break-glass paths documented
and logged instead of forbidden.

**Cannot yet:** N/A — at this level the failure mode isn't missing skill, it's accumulating controls
faster than they earn their keep. Watch for that instead.

**Observable:** New engineers adopt the defaults without being told, and nobody has invented a shadow
workflow to get around them. The controls that exist are few enough that people can name them all.
