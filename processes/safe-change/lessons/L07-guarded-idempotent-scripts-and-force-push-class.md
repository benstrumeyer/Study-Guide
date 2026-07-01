# Guarded, Idempotent Scripts and the Force-Push Class

> Writing changes that are safe to re-run and hard to misfire — and treating destroy/replace/force as a different animal.

**Tier:** Advanced · **Lesson handle:** A hardened version of a real AI-generated script with a guard, an idempotency key, and a confirmation gate

---

## Intuition

Picture a medication dispensing machine at a hospital. The pharmacist loads a patient's prescription, presses "dispense," and two pills come out. The network hiccups. The system retries. Should it dispense two more pills? A well-designed machine says: "I already dispensed for this prescription ID at 14:07 — done." A poorly designed one sends four pills and calls it customer service.

Your integration scripts are that machine. When they run against the GEG panel — posting incentive payouts to a payment provider, syncing updated consent flags to a CRM, writing re-screening eligibility to a behavior-profile tool — they touch real money and real PII. A network timeout, a cold restart, an operator who hit "run" twice because nothing appeared to happen: these are not edge cases. They are Monday mornings. The question is whether your script was built expecting them.

The second intuition is about category. There is a class of operations — force, destroy, replace, truncate, cascade, purge — that behave differently from ordinary writes. They do not fail gracefully. They do not produce a helpful error when misused. They succeed silently and leave you staring at a hole where data used to be. Treating them the same as a regular INSERT is not just naïve; it is operationally dangerous. These words in a script, a SQL statement, an infrastructure plan, or a git command are stop signs. The reflex is: see the word, stop, re-read the whole block, ask "what exactly does this destroy?"

Both habits — idempotency and the force-push reflex — are about respecting irreversibility. An idempotent script reduces the blast radius of a retry storm to zero. A guarded script refuses to fire at all until a human has confirmed scope. Together they make your glue stack the kind of thing a non-technical operations leader can trust at 11 PM when something goes sideways.

---

## What's actually happening

**Idempotency defined.** A function is idempotent if calling it N times produces the same result as calling it once. In database terms: `INSERT ... ON CONFLICT DO NOTHING` is idempotent; a bare `INSERT` is not. In API terms: `PUT /participants/123/consent` with a full body is idempotent; `POST /incentives/pay` without a transaction ID is not. The difference is whether the operation has a natural identity key that the system can use to detect "already done."

In practice, idempotency requires two things: an **idempotency key** (a stable identifier that represents "this specific operation on this specific record in this specific run") and a **check before act** pattern (query whether the key has been recorded, skip if yes, execute and record if no). The key is usually a composite: `run_id + participant_id`, or a hash of the inputs. It gets written to a lightweight log table — or sent as a header to APIs that support it — before the side-effect fires.

**Why AI-generated scripts are unguarded by default.** When you ask an AI coding tool to "write a script that marks all inactive participants as archived," it produces something that works on the first run against a dev dataset. It does not produce something that refuses to run on prod without a flag, aborts if 8,000 rows would be affected instead of the expected 80, or writes an idempotency record before touching anything. The tool optimised for "runs and does the thing." Hardening it is your job — and it is not optional when the target is a panel of real people with real payment records.

**Guards: three layers.** The first layer is the **environment guard**: the script checks which environment it is targeting (prod vs. staging) and refuses to proceed on prod unless an explicit flag (`--env=prod` or `ALLOW_PROD=true`) was passed. This catches the most common class of accident — the operator who ran the script in the wrong terminal window. The second layer is the **scope guard**: after computing the affected rows but before touching anything, the script counts them and compares to a threshold. If the count exceeds the threshold (say, more than 500 participants when you expected 50), it prints the number and exits. The third layer is the **confirmation gate**: for destructive or wide-scope operations, the script prints a summary of exactly what it will do and requires the operator to type a specific string (not just "yes" — something like `archive-inactive-geg-prod`) before proceeding. Each layer is independently valuable; together they make accidental execution nearly impossible.

**The force-push class.** In git, `git push --force` rewrites remote history. If anyone else has pulled since your last push, their local state diverges from the remote silently — they will not know until they try to push again, and resolving it is painful. `git push --force-with-lease` is the safer variant: it checks that the remote tip matches what you last fetched before overwriting. If someone else pushed in the meantime, it refuses. This is the principle in miniature: the safer variant adds a precondition check before the destructive act.

The same pattern appears everywhere in a glue stack. In SQL: `TRUNCATE TABLE participants` vs. `DELETE FROM participants WHERE archived_at < NOW() - INTERVAL '1 year'`. In infrastructure-as-code: a Terraform or Pulumi plan that shows `destroy` or `replace` next to a resource. In a SaaS data operation: a bulk "overwrite all records" API call vs. a field-level patch. The words to watch — **force, destroy, replace, truncate, cascade, purge** — are not inherently wrong. They are signals that the blast radius is potentially unlimited and the operation is likely irreversible. The reflex is not to avoid them but to fully understand them before proceeding.

**Idempotency keys in practice.** For a batch payout script, the key might be `payout_run_2026-06-20_survey-413`. Before writing any payment, the script checks a `processed_payouts` table for that key. If the row exists, the participant was already paid in a previous run — skip. If not, insert the key (in a transaction with the payment record), then call the payment API. If the API call fails after the key is written, the next run will see the key and skip — which is correct because the payment may have gone through before the error was returned. For cases where you genuinely cannot know if the downstream call succeeded, the idempotency key should be sent as a request header to APIs that support it (Stripe's `Idempotency-Key` header is the canonical example) so the provider deduplicates on their end.

**When idempotency is not enough.** Some operations are inherently non-idempotent because their effect is time-dependent or state-dependent in ways you cannot control. Sending an email to a participant cannot be made idempotent by a key alone — the key prevents you from sending twice, but if the key lookup fails and you send, you've still sent twice. For these operations, the idempotency key is still necessary, but you also need an outbox pattern: write the "intent to send" to a durable queue before sending, and mark it complete only after the downstream confirms. This is outside the scope of a single script, but it is the architecture you grow into.

---

## The workflow (copy this)

This is the hardening checklist for any script before it touches production data in a glue stack.

**Step 1 — Name the operation class.**
Is this a read, a write, or a destroy-class operation? Reads are safe to run any time. Writes need idempotency. Destroy-class (anything with force, destroy, replace, truncate, cascade, purge, or bulk overwrite) needs idempotency AND a confirmation gate AND a second reviewer (see L08).

**Step 2 — Add the environment guard.**
At the top of the script, before any connection is opened:
```
if ENV != "prod":
    log("Running in staging — safe to proceed")
elif "--env=prod" not in sys.argv:
    abort("ERROR: This script targets prod. Pass --env=prod to confirm.")
```
The exact syntax varies by language. The principle does not.

**Step 3 — Compute scope before mutating.**
Run the equivalent of a dry-run SELECT to count and sample the affected rows. Print the count. Compare it to an expected threshold hardcoded in the script. If the count exceeds the threshold, print a warning and exit. Never skip this step because "we've run this before and it's always fine."

**Step 4 — Write the idempotency key before the side effect.**
Choose a key that is stable across retries: `run_id + record_id` is usually right. Insert it into a log table (or send it as a header) before the mutation. On re-run, check the key first and skip records that are already processed.

**Step 5 — Add the confirmation gate for destructive scope.**
For any operation that is hard to undo, print a summary ("About to archive 47 participants matching criteria X in the prod GEG database") and require the operator to type a specific confirmation string. Do not use `y/n` — require something specific enough that it cannot be accidentally typed.

**Step 6 — Audit log the run.**
Write a row to a runs log after completion: timestamp, operator, environment, affected count, run ID. This is the record that lets anyone reconstruct what happened without asking the person who ran it.

**Step 7 — For infra plans, scan for the keywords.**
Before applying any infrastructure-as-code plan (Terraform, Pulumi, CDK), read the plan output and search for the strings `destroy`, `replace`, `recreate`. If any appear, stop. Read the full resource block. Understand exactly what is being destroyed and why. Do not apply until you can explain it in one sentence.

---

## Produce the artifact

Take a script that an AI tool generated for a common GEG operation — for example, a Python or Node script that marks a cohort of survey participants as "incentive-paid" by calling a payment provider API in a loop. The original version has no guards, no idempotency, and no confirmation prompt.

Harden it:

1. Add an environment guard at entry that refuses to run against prod without an explicit flag.
2. Add a dry-run mode (`--dry-run`) that prints the participants who would be processed without calling the payment API.
3. Add a scope check: count the affected participants before the loop; if the count exceeds a configurable threshold (default: 100), abort and require an explicit override flag.
4. Add an idempotency check: before calling the payment API for each participant, query a `processed_payments` table (or a local file if the environment has no DB) for `run_id + participant_id`. Skip if found; insert before the API call if not.
5. Add a confirmation gate: print the full scope summary and require the operator to type `pay-incentive-prod` before the loop begins.
6. Add a post-run audit log write.

The artifact is the hardened script side-by-side with a short comment block at the top explaining each guard and why it exists. This comment block is the artifact you would show in a code review to prove the script is safe to hand to another operator.

---

## Pitfalls

**The idempotency key that isn't stable.** Using a timestamp or a UUID generated at script start as the key means every run produces different keys — the check never finds a match, and the protection disappears. The key must be derived from the input data, not from the run context. `hash(participant_id + survey_id + payout_amount)` is stable. `uuid4()` is not.

**The threshold that's too high to catch anything.** A scope guard set to "abort if more than 50,000 rows" provides no protection for a panel of 40,000 participants. Thresholds must be calibrated to the expected operation size — if a typical cohort payout affects 200 people, the threshold should be 500, not 50,000. Review thresholds when the panel grows.

**The confirmation gate that becomes a reflex.** If the operator runs the script every day and types the confirmation string every day without reading the summary, the gate is providing false safety. Confirmation gates work best for infrequent, high-stakes operations. For routine high-volume operations, invest in proper idempotency and automated scope validation instead of a typed prompt.

**Hardening the script but not the scheduler.** A script with perfect guards run manually is still dangerous if it is also wired into a cron job or automation that passes `--env=prod` and pipes `yes` to the confirmation gate programmatically. Guards must be designed with the automation context in mind — scheduled runs need different controls than manual ones (pre-approved scope, separate audit trail).

**Force-with-lease is not force-proof.** `git push --force-with-lease` still rewrites remote history. It is safer than `--force` in multi-developer contexts, but it is still dangerous if you are the only developer and you simply haven't fetched recently. The lease check is only as current as your last fetch. In a team context, force-with-lease is the minimum; in a solo context, ask whether you need a force-push at all or whether a revert commit achieves the same goal without rewriting history.

**"I'll review the Terraform plan after I apply it."** Never apply an infrastructure plan without reading it first. The plan is the only moment when the system tells you exactly what will be destroyed. After apply, that information is gone — you are looking at the new state and guessing at the old. The plan review is not optional overhead; it is the job.

---

## Terms used

**Idempotency key** — A stable identifier that represents a specific operation on a specific record in a specific run, used to detect and skip already-processed work on re-run.

**Environment guard** — A check at script entry that refuses to target a production environment unless an explicit flag has been passed, preventing accidental prod execution.

**Scope guard** — A pre-mutation count of affected rows or records that aborts the script if the count exceeds a configured threshold, surfacing unexpected blast radius before any data is changed.

**Confirmation gate** — A prompt that prints the full operation summary and requires the operator to type a specific string before the destructive portion of the script executes.

**Force-push class** — The category of operations (git push --force, TRUNCATE, destroy, replace, cascade, purge) that succeed silently and leave no easy undo path; they require a distinct review discipline from ordinary writes.

**`--force-with-lease`** — A git push flag that adds a precondition: the remote tip must match what you last fetched before the force-rewrite is allowed, preventing clobber of concurrent pushes.

**Dry-run mode** — A script execution mode that computes and prints what would be done without performing any mutations, used to verify scope before committing to a real run.

**Outbox pattern** — An architecture where the intent to perform a side effect (send email, call API) is written to a durable queue first, and marked complete only after the downstream confirms receipt, enabling safe retry without duplication.

**Audit log** — A durable, append-only record of who ran what operation, when, against which environment, affecting how many records — the document that makes post-incident reconstruction possible without relying on human memory.

---

## Going deeper

The idempotency discipline generalises to the concept of **exactly-once delivery** in distributed systems — a well-studied problem with no perfect solution, only better tradeoffs. The combination of idempotency keys + at-least-once delivery is the practical approximation most production systems use.

For the force-push class in git specifically, the distinction between `--force` and `--force-with-lease` is a microcosm of optimistic concurrency control: you assert that the state you last saw is still current and the system validates that before acting. The same pattern appears in database `UPDATE ... WHERE version = :last_known_version` patterns and in the `if_sha256` parameter in tools like mindex — all of them add a precondition check before a destructive write.

In the Interpret context, the most important extension of this lesson is the **AI-generated glue hardening audit**: a periodic review of every script in the integration estate that asks, for each one, whether it has an idempotency check, an environment guard, and a scope check. Scripts that fail all three checks are the highest-priority items to harden, because they are the ones that will cause the worst incidents on the worst nights — and the ones that will surface in the post-mortem as "we had no idea the script would touch that many records."

The confirmation gate, finally, is not a technical control — it is a social one. Its value is in slowing down the operator enough to actually read the summary. The one time it catches a misconfigured run pays for every time it felt like friction. The senior engineering discipline is to design friction that is proportionate to the irreversibility of the action: a read needs no gate; a reversible write needs idempotency; an irreversible destroy-class operation needs the gate, the threshold, the environment guard, and a second human (L08).
