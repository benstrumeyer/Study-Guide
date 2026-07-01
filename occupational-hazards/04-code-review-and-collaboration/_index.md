# Code Review & Collaboration

> Review is the team's last cheap gate — a genuine read costs 30 minutes; the outage that slips through costs 30 hours and your name on the post-mortem.

---

### Reviewing well

- **Approving a PR you did not actually read** — Open every changed file; if the diff is too large to read in one session, say so and ask for a split instead of rubber-stamping it.

- **LGTM with no substantive comment** — Leave at least one specific observation (logic, edge case, naming, test coverage); a blank approval signals the gate is theater and trains authors to expect none.

- **Bikeshedding style on a large, high-risk PR** — If the PR touches critical paths, spend your review budget on correctness and risk, not formatting; defer style to a linter comment or a follow-up.

- **Attacking the person instead of the code** — Frame every concern on the code: "this loop is O(n²) for large inputs" not "you didn't think this through"; keep the thread objective and resolvable.

- **Reviewing only the diff, ignoring surrounding context** — Open the full file for any non-trivial change; a diff that looks correct can introduce a bug when the caller or the class invariant tells a different story.

- **Approving non-trivial changes without running them locally** — Check out the branch and exercise the affected path before approving anything that touches auth, data mutation, or external integrations.

- **Approving with unresolved threads still open** — Resolve or explicitly defer every open comment before clicking Approve; "approved with nits" with live blocking threads is ambiguous and lets things slip.

- **Not re-reviewing after a force-push** — When an author pushes new commits (or rewrites history), request a re-diff explicitly; treat it as a new review, not a continuation of the old one.

---

### Flow & hygiene

- **Merging your own PR without a second approval** — Require at minimum one human approval from someone outside your own head before merge; for main/master, enforce this via branch protection rules, not social convention.

- **Letting PRs sit for days while context decays** — Set a personal SLA (e.g., first response within one business day); stale PRs breed merge conflicts and force authors to re-explain their own work.

- **Mega-PRs that are impossible to review** — Keep PRs under ~400 changed lines of logic; split by layer (schema → API → UI) or use feature flags to merge incrementally without shipping half-finished work.

- **Requesting review with no description or test plan** — Every PR needs: what changed, why, and how to verify it; a blank description shifts the entire context-gathering burden onto the reviewer.

- **No review SLA, so urgent changes stall on relationships** — Agree on team-wide SLAs (e.g., 1 day for normal, 2 hours for hotfix) and document them; "ping me when you need it" is not a process.

---

## Pre-flight checklist

- [ ] Read every changed file — not just the summary, not just the first file.
- [ ] Left at least one substantive comment; no blank LGTM.
- [ ] Focused style feedback on safe PRs only; correctness first on risky ones.
- [ ] All review threads resolved or explicitly deferred before approving.
- [ ] Checked out and ran non-trivial changes locally before approving.
- [ ] Re-reviewed after any force-push or significant new commit.
- [ ] Second approval in hand before self-merging anything.
- [ ] PR has a description + test plan; no blank request sent.
- [ ] PR is under ~400 logic lines; requested a split if not.
- [ ] Review responded to within team SLA — no silent queue.
