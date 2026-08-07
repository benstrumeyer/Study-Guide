# Dev Tooling Hygiene

This guide is for anyone who writes code with real tooling in their hands — an agent that can run commands, a shell with sudo, a laptop with credentials on it — and wants the habits that build up around that tooling to still be worth something the day someone else's rules show up. That's the economic argument the whole guide runs on: a habit is either an asset or a liability, and you can't tell which just by watching it work today. A bypass flag and a scoped approval can feel identical at 2am — same keystrokes, same speed, same green checkmark — but only one of them survives contact with a policy, an audit, or a teammate who didn't write it. The other one is quietly borrowing against a bill that comes due at the cutover: the day you join an org, inherit a review, or hit a compliance gate, and discover the muscle memory you built has to be rebuilt from scratch, in public, while you're trying to look competent.

To be explicit: this guide does not moralise. Working fast and alone, with bypass flags on, `--force` in your fingers, and root on your own box, is a legitimate way to work — it is not a character flaw and nobody here is going to tell you to slow down for its own sake. The only claim is narrower and load-bearing: some shortcuts are reversible and some aren't, and the irreversible ones are the only category worth building a different habit around, because they're the ones that don't un-happen when you're wrong. Everything else in this guide is just working out, case by case, which shortcuts are which, and what the same-speed substitute looks like.

Three things this guide deliberately leaves to their own guides rather than absorbing: the specifics of behaving inside someone else's production environment once you're in it (deploy windows, break-glass procedure, who can touch what) live in [../production-access-discipline/_index.md](../production-access-discipline/_index.md); where secrets are supposed to live and how they're supposed to move lives in [../secrets-management/_index.md](../secrets-management/_index.md); and the catalogue of things that go wrong specifically because of engineering work — outages, breaches, the stuff with a name and a postmortem — lives in [../occupational-hazards/_index.md](../occupational-hazards/_index.md). This guide is upstream of all three: it's about the keyboard-level habits that determine whether you show up to those situations ready or exposed.

## Start here

If you read nothing else, read [Lesson 01](./lessons/L01-hygiene-is-an-economic-argument.md) for the cost model and [Lesson 06](./lessons/L06-reversibility-at-the-keyboard.md) for the single habit that pays for itself fastest.

## The ladder

| Lesson | Tier | What you'll be able to do |
|---|---|---|
| [01 — Hygiene Is an Economic Argument, Not a Moral One](./lessons/L01-hygiene-is-an-economic-argument.md) | Beginner | Tell a load-bearing shortcut from a free one by asking whether it's reversible, not whether it feels careful. |
| [02 — The YOLO Catalogue](./lessons/L02-the-yolo-catalogue.md) | Novice | Recognize the full family of skip-the-check flags and CLI habits, and swap each for a same-cost scoped substitute. |
| [03 — Your Machine Is an Environment](./lessons/L03-your-machine-is-an-environment.md) | Novice | Treat your laptop as a production environment with blast radius, and shrink what it can destroy. |
| [04 — Credential Hygiene at the Keyboard](./lessons/L04-credential-hygiene-at-the-keyboard.md) | Intermediate | Find where credentials silently accumulate on a dev machine and default projects to non-production so accidents are boring. |
| [05 — Agentic Workflow Hygiene](./lessons/L05-agentic-workflow-hygiene.md) | Intermediate | Configure agent permissions with allow/deny/ask rules instead of a manual/bypass binary, and review agent work in isolation. |
| [06 — Reversibility at the Keyboard](./lessons/L06-reversibility-at-the-keyboard.md) | Intermediate | Build the local habits — branching, early commits, dry-runs, SELECT-before-DELETE — that make mistakes cost seconds. |
| [07 — The Verification Habit](./lessons/L07-the-verification-habit.md) | Advanced | Replace "it should work" with a mechanical check of the exact thing you claimed to verify. |
| [08 — Reproducibility and the Shared Baseline](./lessons/L08-reproducibility-and-the-shared-baseline.md) | Advanced | Pin and commit the environment itself, and pick a reproducibility tool that matches your stack's actual complexity. |
| [09 — Working Inside Someone Else's Rules](./lessons/L09-working-inside-someone-elses-rules.md) | Expert | Slot cleanly into an org's guardrails at the cutover, and disagree with a control productively instead of routing around it. |
| [10 — Setting the Standard](./lessons/L10-setting-the-standard.md) | Master | Design controls other engineers will actually keep, by making the safe path the fast path and naming what's load-bearing. |

## Companion guides

- [../production-access-discipline/_index.md](../production-access-discipline/_index.md) — the rules once you're actually inside someone else's production environment.
- [../data-custody/_index.md](../data-custody/_index.md) — who's allowed to hold what data, and for how long.
- [../secrets-management/_index.md](../secrets-management/_index.md) — where credentials are supposed to live and how they rotate.
- [../hardening-ai-generated-code/_index.md](../hardening-ai-generated-code/_index.md) — vetting the output of agentic coding, not just the process that ran it.
- [../git-workflow/_index.md](../git-workflow/_index.md) — the team-level conventions this guide's local git habits feed into.
- [../environments/_index.md](../environments/_index.md) — the dev/staging/prod boundary this guide assumes exists.
- [../occupational-hazards/_index.md](../occupational-hazards/_index.md) — the incidents these habits are trying to keep you out of.
- [../processes/_index.md](../processes/_index.md) — the organizational side of the controls this guide covers from the keyboard.
- [../habit-formation/_index.md](../habit-formation/_index.md) — the general mechanics of how any habit, good or bad, gets built.
- [../code-review/_index.md](../code-review/_index.md) — where a reviewer catches what your own hygiene habits didn't.
