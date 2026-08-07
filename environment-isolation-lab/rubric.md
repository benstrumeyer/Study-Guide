# Rubric — Environment Isolation Lab

Ten levels. Each says what you can do **unaided**, what you **cannot yet**, and the **behavioural observable** — the
thing someone watching you work would actually see. This is a lab rubric, so almost every observable is an action taken
against a live deployment, not an explanation given at a whiteboard. The upper levels move from building your own
topology to assessing and designing someone else's, including reading an unfamiliar estate on day one of a job.

Self-assess honestly: you are at the highest level where you can do everything listed, without looking it up mid-task.

---

## Level 1 — Deployed something

**Can, unaided:** Install Wrangler, authenticate, confirm which account you're pointed at, scaffold a Worker, run it
locally, deploy it, and hit the resulting URL from another device.
**Cannot yet:** Explain what changed about the code's risk profile the moment it got a URL.
**Observable:** Runs `wrangler whoami` before deploying rather than after something goes wrong. Reads the URL Wrangler
prints and actually opens it.

---

## Level 2 — Two environments exist and one is named production

**Can, unaided:** Configure an environment block, deploy to it, and articulate that this produces a physically separate
Worker named `<name>-<env>` rather than a flag on one Worker. Declare in writing which URL is production and what
you've promised not to do to it.
**Cannot yet:** Say what would actually happen to production if staging went haywire — the answer is still "probably
nothing?" rather than a traced mechanism.
**Observable:** Treats the two deploy commands as different acts. Hesitates before typing `--env production` — and the
hesitation is deliberate, not confusion.

---

## Level 3 — Has a coupling inventory

**Can, unaided:** Enumerate the candidate wires between two environments from memory — account, credentials, data
stores, queues, caches, domain, config, pipeline, observability, third-party dependencies — and state for each whether
it exists in a given setup. Distinguish a deployment boundary from a security boundary, and name what environment
blocks do *not* isolate (billing, quota, account-level token surface, account settings).
**Cannot yet:** Prove any given entry is actually cut; the inventory is a list of intentions.
**Observable:** When shown a new setup, reaches for a list rather than an opinion. Says "separate accounts" without
prompting when someone claims env blocks give them a security boundary.

---

## Level 4 — Data flow traced and proven

**Can, unaided:** Create separate storage resources per environment, declare bindings per environment knowing they are
non-inheritable, and empirically demonstrate that a write on one side is invisible on the other — in both directions.
Point `wrangler tail` at each Worker and confirm log streams don't mix.
**Cannot yet:** Say who could change production, or what credential a deploy is riding on.
**Observable:** Catches the classic inheritance trap in someone else's config within a minute — a binding declared once
at top level with both environments assumed to inherit it. Produces a transcript of a failed cross-environment read
rather than asserting isolation.

---

## Level 5 — Access chain written down and tested

**Can, unaided:** Draw the full path from a human to a production change, including the DNS/zone route that bypasses the
Worker entirely. Mint a least-privilege token scoped to the account and only the permission groups the deploy recipe
needs. Deliberately under-scope a token, attempt a deploy, and read the refusal.
**Cannot yet:** Guarantee that credentials are stored and rotated well — the chain is mapped but its endpoints are still
sloppy.
**Observable:** Has personally seen a permission boundary refuse something. Asks "and who can change DNS?" as a reflex
when reviewing an access model, because that's the hop everyone forgets.

---

## Level 6 — Secret custody is real

**Can, unaided:** Set distinct secrets per environment via the interactive `secret put` flow, explain why the value is
never a CLI argument, and design around the fact that values cannot be read back — rotation is re-put plus redeploy,
recovery is regeneration at the source. Distinguish `vars` (plaintext config) from secrets, and demonstrate a staging
credential being refused by a production dependency.
**Cannot yet:** Get secrets out of a human's hands and into a pipeline safely.
**Observable:** Never asks "can you show me the prod secret?" — asks "can you re-issue it?" Reacts to a shared credential
across environments as a boundary violation, not a convenience.

---

## Level 7 — Deploys through a pipeline, not a laptop

**Can, unaided:** Build CI that deploys staging automatically and production behind a human gate, with environment-scoped
credentials that provably cannot cross. Promote an immutable artifact — upload a version, deploy that specific version
id to staging, then the same id to production — rather than rebuilding per environment. Handle the fact that
version-based deploys apply triggers separately.
**Cannot yet:** Recover confidently when the deploy goes wrong; the forward path is solid, the reverse is theoretical.
**Observable:** Has revoked or stopped using their own laptop's production deploy capability and did not quietly keep it
"just in case." Can point to the version id that is currently serving production.

---

## Level 8 — Rollback is a rehearsed button

**Can, unaided:** Produce and use real pre-deploy / deploy / post-deploy / rollback checklists. Define the rollback
trigger before the deploy starts. Read what is currently serving and how traffic is split, and distinguish an instant
100% rollback from a percentage-based gradual rollout. Has rolled back a real production deployment on purpose and
knows the wall-clock time it took.
**Cannot yet:** Say with evidence that no mechanism connects the two environments — the operational story is strong, the
adversarial proof hasn't been done.
**Observable:** Writes the rollback trigger down *before* pressing deploy. When asked "how long does rollback take?",
gives a measured number rather than "should be quick."

---

## Level 9 — Proves isolation adversarially

**Can, unaided:** Run a structured attack against their own boundary — cross-environment reads and writes, credential
reuse, deploy-token misuse, secret deletion and restore — and document each attempt failing with command and output.
Produce a dated isolation attestation listing every coupling, its elimination, its evidence, and the couplings
consciously accepted with reasons.
**Cannot yet:** Do this at estate scale, or transfer the judgement to a system they didn't build.
**Observable:** Tries to break their own work before anyone else does, and treats an untested control as an absent one.
Says "accepted, because X" about a residual risk rather than omitting it from the writeup.

---

## Level 10 — Designs and audits other people's topologies

**Can, unaided:** Choose between separate accounts and separate projects for a real system and defend the tradeoff in
blast radius, quota, credential surface, and administrative cost. Express environments as a first-class concept in IaC
so parity is enforced rather than checked. Extend the pattern to a system with a database — migrations, seed and
anonymized data, backup/restore, and a structural (not disciplinary) answer to "can staging read prod data?" Walk into
an unfamiliar estate on day one and, within an afternoon, produce a findings note: the three chains traced as far as
access allows, the couplings found, the ones that matter ranked, and a first remediation that is small enough to
actually happen.
**Cannot yet:** — this is the top of this ladder; from here the work is organisational, not technical.
**Observable:** In an interview or on day one, asks the three chain questions — where does data flow, what's the path
from a human to a production change, who can read the secrets — and grades the answers without sounding like an
auditor. Notices the staging-points-at-a-prod-replica arrangement immediately, and proposes a structural fix rather
than a rule about being careful.

---

**Related ladders:** [environments](../environments/_index.md) for the conceptual model behind these levels,
[production-access-discipline](../production-access-discipline/_index.md) for levels 5 and 9,
[secrets-management](../secrets-management/_index.md) for level 6,
[release-management](../release-management/_index.md) and [cicd-pipelines](../cicd-pipelines/_index.md) for levels 7-8.
