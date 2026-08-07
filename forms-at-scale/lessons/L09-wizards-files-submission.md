# Wizards, Files, and the Submission Lifecycle
> A long form is one model wearing a multi-step costume; uploads are a side quest with their own state machine; and a submit button is a distributed-systems problem wearing a UI skin.

**Tier:** 9/10 - Wizards, Files, and the Submission Lifecycle | **Lesson handle:** `wizards-files-submission`

## Intuition

Picture a mortgage application. Forty-plus fields, a dozen conditional branches, three document uploads, and a user who will absolutely close the tab halfway through to go find their W-2. If you build that as one `<form>` with one submit button, you get a wall of anxiety and a single catastrophic failure point. If you build it as ten separate forms hitting ten separate endpoints, you get ten separate sources of truth that drift out of sync and a user who has to redo step 3 because step 7 revealed a problem.

The fix for the first nine lessons' worth of concepts is not "add more screens." It's a reframe: **a wizard is a view, not a data model.** The steps are just which subset of one underlying form state is currently visible and being validated. Under the hood there is still one schema (Lesson 4), one trust boundary (Lesson 5), one autosave pipeline (Lesson 8). The wizard just decides what's on screen and which slice of validation gates "Next."

Files break this pattern in one specific way: a file isn't like a text field that you can serialize into a draft blob and restore later. It has a byte payload that has to go somewhere durable (usually not your form's autosave endpoint) before the rest of the form can reference it. So a file field's real value in your model isn't the file — it's a pointer to an upload that already happened. The form field is "please tell me the ID of a file you already uploaded," not "please carry 4MB of binary through my JSON state."

And submission — the moment everything becomes real — is the one place in the whole form lifecycle where "just try again" is not a safe recovery strategy. If a user double-clicks Submit, or their WiFi flakes right after the request left but before the response arrived, you cannot let that become two orders, two accounts, two charged cards. Submission needs its own careful design: idempotency, a loading state that can't be re-triggered, and — the part everyone forgets — a *recoverable* failure state that doesn't just throw the user back to a blank form.

This lesson is about the shape that holds all of that together without becoming its own mess.

## What's actually happening

**The wizard is a router over one form state, not N forms.** Every rung before this one assumed "the form" and "the model" were basically the same object. A wizard adds a second, orthogonal piece of state: *which step is active*, plus *which steps are complete enough to jump to*. Critically, this step state and the field state don't share a lifecycle. Field state (values, dirty, touched, errors — Lesson 2 and 3) belongs to the whole form and outlives any single step. Step state is navigation — it can even live in the URL, which is what makes a wizard resumable across a page refresh or a pasted link.

This is the crux most homegrown wizards get wrong: they scope form state *to the step component*. Step 2 mounts, creates its own `useState`/`useForm` instance, and when the user goes back to step 1 and returns, step 2 has forgotten what it had. The fix is boring but non-negotiable: the resolver-driven form instance (Lesson 4) is created once, above the step router, and each step is a *view* into slices of that one instance — the same field-state objects survive being scrolled off screen and back on.

**Per-step validation is a subset check, not a separate schema.** You already have one schema for the whole model (Lesson 4). A step's "can I click Next" check validates only the fields that belong to that step — usually by picking a sub-schema (`schema.pick({...})` in Zod, or a step-to-field-names map you feed into `trigger(['field1','field2'])` in React Hook Form) and running it against current values. The full schema still runs at final submit, because a field a user "passed" on step 2 can be invalidated later by something they typed on step 5 (a classic case: step 2 collects "household size," step 5 collects "dependents," and dependents can't exceed household size − 1). Don't let per-step gating trick you into thinking per-step validation is sufficient — it's a UX gate, not the source of truth. Cross-field validation belongs on the whole model at submit time even when it also runs live on the step where the second field lives (see Lesson 6).

**Resumability means step + field state both have to survive a reload.** This is autosave (Lesson 8) plus one more piece: the current step index (or step slug) has to be persisted alongside the draft, and on load you don't just restore field values — you also restore which step to render, ideally by putting it in the URL (`/apply/step-3`) so back/forward and reload both work correctly and a support agent can literally send a user a link to their unfinished step 5. A wizard that resets to step 1 on every reload while claiming to "autosave" has technically saved the data and completely failed the resumability promise, because the user still has to re-click through four screens to get back to where they were.

**File fields are a two-phase commit, not a form field.** The naive approach — hold the `File` object in form state and upload it at final submit — has two failures baked in. First, if the user is on step 2 of 6, that file sits in memory doing nothing for potentially minutes, and if they refresh the page (which your autosave should tolerate!) the browser cannot rehydrate a `File` object from localStorage or a server draft — file blobs are not serializable the way text is. Second, bundling a multi-megabyte upload into the same request as the rest of the form data means one slow or failed upload blocks the whole submission and forces a full-form retry over a large payload.

The fix: **upload eagerly, on selection, to a dedicated endpoint, and store only the resulting reference (an ID, key, or URL) in form state.** The file field's "value" for form-model purposes becomes something like `{ fileId: "up_8f2...", filename: "w2-2025.pdf", status: "uploaded" }`. This reference *is* plain serializable data, so it survives autosave and draft recovery exactly like a text field. The actual upload gets its own tiny state machine — idle → uploading (with progress) → uploaded / failed — scoped to that field, independent of overall form submission. If it fails, the user retries just that upload, not the whole form. If they never got that far, the reference is just absent and the field shows as empty/incomplete, same as any other required field.

This also solves orphaned uploads gracefully in one direction but creates a cleanup obligation in the other: if a user uploads a file, then abandons the form entirely, you now have a file in storage nothing points to. That's a server-side garbage-collection job (expire unreferenced uploads after N days), not a form-state concern — mentioned here because it's the honest cost of eager upload, not because the form layer should solve it.

**Submission needs to be idempotent and double-submit-proof by construction, not by discipline.** "Disable the button while submitting" is necessary but not sufficient — it stops a double *click*, not a double *request*. A request can be resent by the network layer, a flaky retry, or a user who force-refreshes right as the spinner shows and the browser fires the request again on reload. The robust pattern has two halves:

1. **Client half:** generate an idempotency key (a UUID) the moment the user *starts* a submission attempt — not fresh on every retry — and send it as a header or field on every retry of that same logical submission. Store this key alongside the draft so even a page reload mid-submission reuses the same key.
2. **Server half:** the endpoint treats that key as a dedup token. First time it sees a key, it processes normally and records the result keyed by that ID. Any subsequent request with the same key returns the *original* result (success or the original structured error) without reprocessing — no second order, no second charge.

This is a server-side responsibility your client can't fully guarantee alone, but the client has to hold up its end: reuse the key across retries and never silently regenerate a new one just because the first attempt seemed to fail (a "failure" might have actually succeeded server-side and the response just got lost).

**Submission failure needs a state that isn't "back to blank form."** The three outcomes of a submit attempt are success, a validation-shaped failure (422 with field errors — this is the Lesson 5 trust-boundary case, map errors back onto fields and return the user to the relevant step), and an infrastructure failure (timeout, 500, offline). For the last case, the correct behavior is: keep the draft, keep the idempotency key, surface a retry affordance, and do not clear form state. The worst version of this — and it's extremely common — is a submit handler that optimistically clears the form or navigates away before confirming success, so a failed submission both loses the user's data *and* tells them nothing happened when something might have.

## The workflow (copy this)

```mermaid
stateDiagram-v2
    [*] --> Editing: draft loaded / new form
    Editing --> StepValidating: click Next
    StepValidating --> Editing: step invalid, errors shown
    StepValidating --> Editing: step valid, advance step + persist step index
    Editing --> Editing: file selected -> upload sub-machine runs, ref stored on success
    Editing --> Submitting: click Submit on final step
    Submitting --> Success: 2xx, same idempotency key
    Submitting --> FieldErrors: 422, errors mapped to fields/steps
    Submitting --> RetryableFailure: timeout/5xx/offline
    FieldErrors --> Editing: jump to offending step, draft intact
    RetryableFailure --> Submitting: retry, same idempotency key, draft intact
    Success --> [*]: draft cleared, confirmation shown
```
**Takeaway: every failure path returns to an intact draft — only success clears it, and retries never mint a new idempotency key.**

1. **Model the wizard as step metadata over one form instance.** Define steps as `{ id, title, fields: string[] }[]`. Create the form instance once (schema-driven, Lesson 4) above the step router. Steps read/write slices of it; none of them own their own state.
2. **Persist current step alongside the draft.** Put it in the URL if you can (`/wizard/:stepId`) and mirror it into whatever autosave payload you already send (Lesson 8). On load, restore both values and step together — resuming to a blank step 1 with restored data is a bug, not a fallback.
3. **Gate "Next" with a sub-schema, not a bespoke check.** `stepSchema = fullSchema.pick(stepFields)`; run it against current values; block navigation and show errors if it fails. Don't duplicate rules by hand here — derive from the one schema.
4. **Give every file field its own tiny upload machine.** On file selection: upload immediately to a dedicated endpoint, track `idle | uploading | uploaded | failed` plus progress locally to that field, and only write the *reference* (id/url/filename/size) into the shared form model once upload succeeds. Never put a raw `File` object into state that autosave will try to serialize.
5. **Re-run full-model validation at final submit, not just the last step's.** Cross-field rules spanning multiple steps must be checked against the complete, current model before anything is sent — a value changed on step 2 after step 5 was already "passed" is exactly the case that slips through if you trust per-step gates alone.
6. **Mint one idempotency key per submission attempt and reuse it across retries.** Generate it when the user first clicks Submit; persist it with the draft; send it on every retry of that attempt; only discard it (and the draft) on confirmed success.
7. **On submit, disable the trigger and show a state that can't be double-fired** — not just a disabled button (belt), but a client-side guard that ignores a second submit call entirely if one is already in flight (suspenders).
8. **Branch the response three ways and handle each without destroying the draft:** success clears everything and confirms; a 422 maps errors back to fields *and* jumps the user to the first offending step; anything else (timeout, 5xx, offline) shows a retry affordance and leaves the draft and idempotency key untouched.

## Produce the artifact

Build a 3-step wizard (Personal Info → Documents → Review) with one Zod schema, an eager-upload file field, and idempotent submission. This is deliberately compact — the shape matters more than the field count.

```ts
// schema.ts
import { z } from "zod";

export const fullSchema = z.object({
  fullName: z.string().min(1, "Required"),
  email: z.string().email(),
  idDocument: z.object({
    fileId: z.string(),
    filename: z.string(),
  }).nullable().refine(v => v !== null, "Upload required"),
  confirmAccurate: z.literal(true, {
    errorMap: () => ({ message: "You must confirm before submitting" }),
  }),
});

export type FormValues = z.infer<typeof fullSchema>;

export const steps = [
  { id: "personal", title: "Personal Info", fields: ["fullName", "email"] as const },
  { id: "documents", title: "Documents", fields: ["idDocument"] as const },
  { id: "review", title: "Review", fields: ["confirmAccurate"] as const },
];
```

```tsx
// FileField.tsx — the eager-upload sub-machine, isolated from form submission
import { useController, Control } from "react-hook-form";
import { useState } from "react";
import { FormValues } from "./schema";

type UploadState =
  | { status: "idle" }
  | { status: "uploading"; progress: number }
  | { status: "failed"; message: string };

export function FileField({ control }: { control: Control<FormValues> }) {
  const { field } = useController({ name: "idDocument", control });
  const [upload, setUpload] = useState<UploadState>({ status: "idle" });

  async function handleSelect(file: File) {
    setUpload({ status: "uploading", progress: 0 });
    field.onChange(null); // clear any stale reference while re-uploading
    try {
      const body = new FormData();
      body.append("file", file);
      const res = await fetch("/api/uploads", { method: "POST", body });
      if (!res.ok) throw new Error("Upload failed");
      const { fileId } = await res.json();
      field.onChange({ fileId, filename: file.name }); // reference only, into form state
      setUpload({ status: "idle" });
    } catch (e) {
      setUpload({ status: "failed", message: "Couldn't upload — try again." });
    }
  }

  return (
    <div>
      <input
        type="file"
        onChange={e => e.target.files?.[0] && handleSelect(e.target.files[0])}
        aria-describedby="doc-upload-status"
      />
      <div id="doc-upload-status" role="status">
        {upload.status === "uploading" && "Uploading..."}
        {upload.status === "failed" && upload.message}
        {field.value && `Uploaded: ${field.value.filename}`}
      </div>
    </div>
  );
}
```

```tsx
// useSubmission.ts — idempotent, double-submit-proof submit
import { useRef, useState } from "react";
import { FormValues } from "./schema";

type Outcome =
  | { kind: "success" }
  | { kind: "fieldErrors"; errors: Record<string, string> }
  | { kind: "retryable"; message: string };

export function useSubmission() {
  const [outcome, setOutcome] = useState<Outcome | null>(null);
  const [submitting, setSubmitting] = useState(false);
  const idempotencyKey = useRef<string>(crypto.randomUUID()); // minted once, reused on retry
  const inFlight = useRef(false);

  async function submit(values: FormValues) {
    if (inFlight.current) return; // suspenders: ignore a second concurrent call
    inFlight.current = true;
    setSubmitting(true);
    try {
      const res = await fetch("/api/applications", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          "Idempotency-Key": idempotencyKey.current,
        },
        body: JSON.stringify(values),
      });

      if (res.ok) {
        setOutcome({ kind: "success" }); // only success clears the draft, done by caller
        return;
      }
      if (res.status === 422) {
        const { errors } = await res.json();
        setOutcome({ kind: "fieldErrors", errors }); // map onto fields, keep draft
        return;
      }
      setOutcome({ kind: "retryable", message: "Something went wrong. Your progress is saved." });
    } catch {
      setOutcome({ kind: "retryable", message: "You appear to be offline. Your progress is saved." });
      // idempotencyKey.current is NOT regenerated — the next retry reuses it
    } finally {
      inFlight.current = false;
      setSubmitting(false);
    }
  }

  return { submit, submitting, outcome };
}
```

Verify by hand: (1) refresh mid-wizard on step 2 — you land back on step 2 with values intact, not step 1; (2) select a file, then immediately go back a step and forward again — the uploaded reference persists; (3) kill the network, hit Submit, restore the network, hit Submit again — the server should see one idempotency key and process it once; (4) force a 422 response — the user should land on the exact step containing the bad field with the draft untouched.

## Pitfalls

- **Scoping form state to the step component.** Each step gets its own `useForm()`/`useState`, so navigating away and back loses that step's edits. One form instance, many step views.
- **Trusting per-step validation as the whole story.** A cross-field rule spanning steps 2 and 5 will silently pass if you only ever validate the currently visible step's fields. Re-validate the full model at submit.
- **Putting a raw `File` object in autosaved state.** It can't serialize to JSON or localStorage meaningfully, and reload will either crash or silently drop it. Store only the post-upload reference.
- **Uploading files at final submit instead of on selection.** Couples a slow/fragile operation to the highest-stakes moment in the whole flow and makes a stuck 4MB upload block a form full of otherwise-valid text fields.
- **Regenerating the idempotency key on every retry.** Defeats the entire point — the server now sees each retry as a brand-new request and can create duplicates. Mint once per logical attempt, reuse until success.
- **Disabling the submit button but not guarding the handler itself.** A double-fire can come from more than a click — keyboard Enter in a text field, a second event from a flaky mobile browser, a re-render race. Guard the function, not just the affordance.
- **Clearing the draft optimistically before confirmation.** If the request then fails, the user has lost their work and has no idea whether it actually went through. Clear only on confirmed success.
- **Resetting to step 1 on reload even though field values were restored.** Technically "the data is saved," but the user experience is still "start over," which is the thing resumability exists to prevent.
- **Forgetting orphaned uploads.** Every eager-upload field creates files nobody may ever reference if the user abandons the form; someone (server-side, out of scope for the form itself) needs to garbage-collect them.

> **Common misconception:** "A multi-step form needs multi-step state." It needs multi-step *navigation* over single-step *data*. The moment you give each step its own copy of the model, you've built N forms stapled together, not one wizard — and every cross-step bug you'll hit traces back to that split.

## Terms used

- **Wizard** — a UI pattern that shows one form's fields in sequential, navigable steps while the underlying data model stays unified.
- **Resumability** — the property that a user can leave a multi-step flow (reload, close tab, come back later) and return to the same step with the same data, not just the same data at step 1.
- **Sub-schema / step schema** — a subset of the full validation schema scoped to one step's fields, used to gate "Next" without duplicating rules.
- **Eager upload** — uploading a file the moment it's selected, before final form submission, so the form model only ever holds a serializable reference to it.
- **Idempotency key** — a client-generated token attached to a submission attempt and reused across retries, letting the server recognize and dedupe repeated requests for the same logical action.
- **Double-submit-proof** — resistant to a request being sent more than once for a single user intent, whether from a double click, a retry, or a network-layer resend.
- **Retryable failure** — a submission failure (timeout, 5xx, offline) where the correct response is to preserve the draft and idempotency key and offer retry, as opposed to a validation failure that requires the user to change something.
- **Sub-transaction** — treating an upload (or any side effect) as its own independent success/failure unit, separate from the transaction that is the overall form submission.

## Going deeper

- Read your ATS or payment provider's docs on idempotency keys (Stripe's is the most commonly referenced public example of the pattern) to see the server-side half of this contract in a system you didn't build.
- Look at how `react-hook-form`'s `trigger()` accepts a field-name array — this is the mechanism most libraries expose for "validate a subset," which is exactly what step-gating needs.
- If your framework supports nested/parallel routes (Next.js App Router, Remix), study how they model wizard steps as routes — it's the cleanest way to get step persistence in the URL for free.
- Look at resumable upload protocols (like the tus protocol) if your files are large enough that a single eager `fetch` upload isn't resilient to interruption — chunked/resumable upload is the same "own sub-transaction" idea taken further.

## Check yourself

<details>
<summary>Answers</summary>

1. **Why shouldn't each wizard step own its own form state?** Because navigating away and back would lose that step's data and break cross-step validation — the model needs to persist for the life of the whole wizard, not the life of one step's mount.
2. **Why can't a `File` object just live in form state alongside text fields?** It isn't serializable the way autosave/draft-recovery needs — it can't survive a JSON round-trip or localStorage, so reload would lose or crash on it. Upload it eagerly and store only a reference (id/filename/url).
3. **What's wrong with disabling the submit button as your only double-submit defense?** It stops a second click but not a second *request* — network retries, reload-mid-request, or event races can still fire the handler again. You need an idempotency key server-side and an in-flight guard client-side too.
4. **Why does full-model validation still need to run at final submit, even if every step already validated cleanly?** Because cross-field rules can span steps, and a value changed later can invalidate a field that was "passed" on an earlier step before that later value existed.
5. **On a retryable failure (timeout/offline), what should happen to the draft and the idempotency key?** Both should be preserved untouched — the draft stays intact for a retry, and the same idempotency key is reused so the server can dedupe if the original request actually succeeded.

</details>

## TL;DR

- A wizard is navigation over one form model — one schema, one form instance, steps are just views into slices of it.
- Gate step navigation with a sub-schema derived from the full schema; still re-validate the whole model at final submit for cross-step rules.
- Persist the current step alongside the draft (ideally in the URL) so resumability restores both data and position, not just data.
- Upload files eagerly on selection to their own endpoint; store only a serializable reference in form state, never the raw `File`.
- Give each file field its own small state machine (idle/uploading/uploaded/failed) independent of overall form submission.
- Mint one idempotency key per submission attempt, reuse it across every retry, and never regenerate it on failure.
- Guard against double-submit at the handler level (in-flight check), not just by disabling the button.
- Branch submit outcomes three ways: success (clear draft), 422 field errors (map to fields, jump to step, keep draft), retryable failure (keep draft and key, offer retry).
- Never optimistically clear the draft before success is confirmed.
- Orphaned uploads from abandoned forms are a real cost of eager upload — plan server-side cleanup, even though it's outside the form layer itself.
