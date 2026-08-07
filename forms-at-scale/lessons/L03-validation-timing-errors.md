# Validation and the Timing of Errors
> A rule tells you a field is wrong; a timing policy decides when the user is allowed to find out.

**Tier:** 3/10 - Validation and the Timing of Errors | **Lesson handle:** `validation-timing-errors`

## Intuition

Picture two versions of the same signup form. Both have identical validation rules: email must look like an email, password must be at least eight characters. In version A, the moment you type the second character of your email, a red border and "Invalid email" message appear under the field. It stays there, screaming at you, while you're still typing the rest of your address. In version B, nothing happens while you type. You finish the email field, tab away, and if it's malformed, the error appears then — calm, expected, like the form waited for you to actually finish the thought.

Same rules. Wildly different experience. The rule — "is this a valid email" — is the easy 20% of validation. The timing — "when do I get to tell you that" — is the hard 80%, and it's the part most tutorials skip because it doesn't fit in a code snippet.

This lesson is about that gap. You already know from Lesson 2 that a field carries `dirty` and `touched` alongside its `value`. This lesson is where that metadata finally earns its keep: it's the input to a *timing policy* that decides, field by field and moment by moment, whether an error message is allowed on screen.

## What's actually happening

Validation has two independent halves, and conflating them is the root of almost every bad forms experience:

1. **The rule** — a pure function of a value (and maybe other field values) to a validity verdict. `isValidEmail(value)`. Deterministic, synchronous (for now — async rules arrive in Lesson 6), no opinion about UI.
2. **The policy** — a function of field state (`dirty`, `touched`, `submitted`) to a boolean: *should the rule's verdict be shown right now?*

A rule can return "invalid" on keystroke one, but the policy can suppress it until the user leaves the field. The rule doesn't change. Only visibility changes. Once you split these, "when do errors show" stops being a per-field ad-hoc decision and becomes one small function you write once and reuse everywhere.

### The dominant timing policy: validate late, then eagerly

The pattern that shows up in almost every well-regarded form (and independently, because it falls directly out of thinking about the user's mental model) is:

- **Before first blur (or first submit attempt), show nothing.** The user is mid-thought. An email field showing "invalid" while you've typed `ben@gm` is not information, it's noise.
- **After the field is touched (blurred once) or the form has been submitted once, switch to eager mode for that field:** now re-validate and re-render the error on every keystroke, so the moment the input becomes valid, the error clears immediately.

This is asymmetric on purpose. Getting *into* the error state is patient (wait for blur or submit). Getting *out* of the error state is impatient (clear on the very next valid keystroke). The asymmetry matches how people actually fix mistakes: they don't want to be told they're wrong while composing, but once they know they're wrong, they want instant confirmation the moment they've fixed it — not a report card that finalizes only when they blur away again.

### Submit is the great equalizer

Whatever the per-field policy has decided so far, submission changes the rules for the whole form at once: on submit, every field is treated as touched, every rule is re-run, and if anything fails, all of those errors surface simultaneously — including on fields the user never got near. This is non-negotiable. A user can hit "Continue" having never focused the third field on the page; the form still owes them a validation pass on that field before it lets the API call happen. Marking every field touched on submit is how the same per-field policy function produces "show it" without needing a special case.

### Where the error physically goes

Rule and timing get all the conceptual attention, but placement is where forms fail silently: an error that renders in a `<div>` twenty pixels below the wrong field, or a single toast at the top of a fifteen-field form ("There were errors, please review"), technically shows the truth and still fails the user. The mechanical rule: an error for a field renders immediately adjacent to that field — normally directly below it — never centralized, never batched into a summary-only view (a summary can *additionally* exist, and should, for accessibility — that's Lesson 7's territory — but it's a supplement, not a replacement).

## The workflow (copy this)

```
1. Write the rule as a pure function        → verify: same input always produces same verdict, no DOM/state reads
2. Attach rule to field, run on every change → verify: validity is recomputed in state after each keystroke (silently)
3. Write the timing policy as: touched || submitted → shouldShowError
4. Render error only when shouldShowError && !valid → verify: fresh field shows nothing while typing
5. On blur, set touched=true                 → verify: error appears the instant you tab away from an invalid field
6. On submit, mark ALL fields touched, re-validate ALL → verify: untouched invalid fields now show errors too, submit blocked
7. Place each error in the DOM beside its field → verify: no shared/global error region for field-level messages
```

The critical discipline: steps 2 and 3 must stay separate functions. It is extremely tempting to write `if (touched && !valid) setError(...)` inline inside the change handler and call it done — but then your timing logic is duplicated in every field's handler, and changing the policy later (say, from "on blur" to "on blur OR 3 seconds idle") means hunting through every field instead of editing one function.

## Produce the artifact

A minimal but real implementation — a signup form with two fields, one schema-free (rules by hand, since Schema-Driven Validation is Lesson 4), demonstrating rule/policy separation, validate-late-then-eager, and submit-marks-everything.

```jsx
// validators.js — pure rules, no knowledge of UI or timing
export const rules = {
  email: (value) => {
    if (!value) return "Email is required";
    if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value)) return "Enter a valid email";
    return null; // null = valid
  },
  password: (value) => {
    if (!value) return "Password is required";
    if (value.length < 8) return "Password must be at least 8 characters";
    return null;
  },
};
```

```jsx
// useFieldTiming.js — the policy, written once, reused by every field
export function shouldShowError({ touched, submitted, error }) {
  return Boolean(error) && (touched || submitted);
}
```

```jsx
// SignupForm.jsx
import { useState } from "react";
import { rules } from "./validators";
import { shouldShowError } from "./useFieldTiming";

const initialValues = { email: "", password: "" };

export function SignupForm() {
  const [values, setValues] = useState(initialValues);
  const [touched, setTouched] = useState({ email: false, password: false });
  const [submitted, setSubmitted] = useState(false);
  const [status, setStatus] = useState("idle"); // idle | submitting | error | success

  // Rule pass runs on every render — cheap, pure, always current.
  const errors = {
    email: rules.email(values.email),
    password: rules.password(values.password),
  };
  const isValid = Object.values(errors).every((e) => e === null);

  function handleChange(field) {
    return (e) => setValues((v) => ({ ...v, [field]: e.target.value }));
  }

  function handleBlur(field) {
    return () => setTouched((t) => ({ ...t, [field]: true }));
  }

  async function handleSubmit(e) {
    e.preventDefault();
    setSubmitted(true); // step 6: submit marks every field, unconditionally

    if (!isValid) return; // re-check on submit even if the button was somehow reachable

    setStatus("submitting");
    try {
      await fakeApiCall(values);
      setStatus("success");
    } catch {
      setStatus("error");
    }
  }

  return (
    <form onSubmit={handleSubmit} noValidate>
      <div>
        <label htmlFor="email">Email</label>
        <input
          id="email"
          value={values.email}
          onChange={handleChange("email")}
          onBlur={handleBlur("email")}
        />
        {shouldShowError({ touched: touched.email, submitted, error: errors.email }) && (
          <p className="field-error">{errors.email}</p>
        )}
      </div>

      <div>
        <label htmlFor="password">Password</label>
        <input
          id="password"
          type="password"
          value={values.password}
          onChange={handleChange("password")}
          onBlur={handleBlur("password")}
        />
        {shouldShowError({ touched: touched.password, submitted, error: errors.password }) && (
          <p className="field-error">{errors.password}</p>
        )}
      </div>

      <button type="submit" disabled={status === "submitting"}>
        {status === "submitting" ? "Creating account…" : "Sign up"}
      </button>
    </form>
  );
}

async function fakeApiCall(values) {
  return new Promise((resolve) => setTimeout(resolve, 500));
}
```

Trace it: type a malformed email — nothing shows (untouched, unsubmitted). Tab to password — the email field is now `touched`, `shouldShowError` flips true, the message renders directly under the email input. Fix the email to be valid — `errors.email` becomes `null` on the very next keystroke, message disappears immediately, no need to blur again (that's the "eager on the way out" half). Leave both fields empty and hit Submit — `submitted` becomes true, both errors render simultaneously, even though password was never touched.

```mermaid
flowchart TD
    A[Field state changes] --> B{Field touched\nOR form submitted?}
    B -- No --> C[Suppress error\nrender nothing]
    B -- Yes --> D{Rule verdict\nfor current value}
    D -- valid --> E[Clear error immediately]
    D -- invalid --> F[Render error\nbeside the field]
```
**The same touched-or-submitted check gates every field; only the rule verdict differs per field.**

## Pitfalls

- **Validating on every keystroke from field one.** This is the single most common forms mistake: wiring the rule directly to `onChange` with no timing gate produces the "red border while I'm still typing my email" experience from the intuition section. The rule ran correctly; the policy was missing.
- **Confusing "eager after touch" with "eager always."** Once touched, a field should clear its error the instant it becomes valid — but that doesn't mean showing new errors on every keystroke of a field the user hasn't left yet mid-first-attempt is wrong on its own; it's a legitimate stricter policy for some fields (e.g., password strength meters). The mistake is applying eager-from-keystroke-one to *every* field by default. Reserve it for fields where instant feedback is the point (character counters, strength meters), and use validate-late-then-eager everywhere else.
- **Forgetting the submit-time full re-validation.** If a field's error is gated purely on `touched`, and the user never focuses that field, they can submit a form with a required field silently empty — the submit handler must independently mark everything touched and re-run every rule, not just check `isValid` and trust the existing touched map.
- **Disabling the submit button instead of validating on submit.** `disabled={!isValid}` looks like an equivalent shortcut, but it silently blocks the user with no error message anywhere — they click a dead button and get nothing. Always let submit fire, validate, and *show* errors on failure; reserve disabling for the in-flight/submitting state, not for "form incomplete."
- **A single global error banner instead of per-field placement.** "Please fix the errors below" at the top of the form, with no marks on the actual fields, forces the user to hunt. Errors belong next to their field; a summary is an addition for screen readers (Lesson 7), never a substitute.
- **Re-deriving validity in multiple places.** If the rule is called once to decide whether to show red, and called again with slightly different logic to decide whether the submit button is enabled, the two will eventually disagree. Compute `errors` once per render and derive both `isValid` and each field's display from that single object.

> **Common misconception:** "Validate on blur" means the *rule* only runs on blur. In a correct implementation the rule runs continuously (every render, off every keystroke) — it's cheap and pure. What happens on blur is that `touched` flips to true, which is what the *policy* checks to decide whether to finally show the verdict that was already being computed. If you only run the rule itself on blur, the "clear error the instant it's fixed" behavior breaks, because nothing re-checks validity until the next blur.

## Terms used

- **Rule** — a pure function from a field's value to a validity verdict (valid, or an error message). No side effects, no knowledge of when it's displayed.
- **Timing policy** — the function deciding whether an already-computed error is currently allowed to render, based on field state like `touched` and `submitted`.
- **Validate late, then eagerly** — the standard policy: suppress errors until first blur or first submit, then update the error on every subsequent keystroke.
- **Touched** — (from Lesson 2) the field has been focused and then blurred at least once.
- **Submitted** — the form-level flag that a submit attempt has occurred; on submit, treat every field as if it were touched.
- **Error placement** — the convention that a field's error message renders in the DOM adjacent to that field, not in a shared or centralized location.
- **Validation pass** — running every field's rule against its current value, typically done wholesale at submit time regardless of individual touched states.

## Going deeper

- Compare this lesson's hand-rolled `rules` object to what Lesson 4 (Schema-Driven Validation) replaces it with — the timing policy here is unaffected by that swap; only where the rules live changes. That's the tell that you split rule from policy correctly.
- Look at how a UI library you already use (whatever your team's component kit is) exposes `touched` and `error` props on its inputs, and check whether its default timing matches validate-late-then-eager or does something else — many form libraries default to "eager from the start" for simplicity and expect you to opt into the friendlier policy.
- The submit-marks-everything behavior foreshadows Lesson 5 (The Trust Boundary): the server will also reject the whole submission at once and return structured errors per field, which get mapped onto this exact same per-field error slot — the display mechanism you build here is reused, not rebuilt, when errors start coming from a network response instead of a local rule.

## Check yourself

<details>
<summary>Answers</summary>

1. **Why does a rule need to run on every keystroke even if the error is not shown until blur?**
   Because the moment the field becomes touched (or the form is submitted), the *already-current* verdict needs to be ready to display instantly — and because the "eager on the way out" behavior (clearing the error the instant a fix is typed) requires the rule to be continuously re-evaluated, not re-triggered only at blur.

2. **What's wrong with `disabled={!isValid}` on the submit button as your only validation mechanism?**
   It blocks the user with no explanation — they get a dead button and no error messages anywhere on the form, since nothing ever set `touched` or `submitted` to trigger error display.

3. **A form has one global "There were errors" banner at the top and no per-field messages. What's the fix, and why isn't the banner useless?**
   Add per-field error messages placed directly beside each invalid field — that's where the user is looking. Keep the banner as a supplementary summary (useful for accessibility, covered in Lesson 7), not as the primary mechanism.

4. **Why does submitting the form need to mark every field as touched, even fields the user never focused?**
   Because the per-field error is gated on `touched || submitted`; without forcibly setting `submitted = true` (or touching every field) on submit, an untouched invalid field would stay silent forever and the user could submit incomplete data with no visible error.

5. **Describe the asymmetry in "validate late, then eagerly." What goes in slow, what comes out fast?**
   Errors appear only after a deliberate signal — first blur or first submit attempt (slow, patient). But once an error is showing, it clears the instant the value becomes valid, without needing another blur or submit (fast, impatient) — matching how a user wants to be left alone while composing but reassured instantly once they've corrected a mistake.

</details>

## TL;DR

- Split every field into two independent pieces: the **rule** (pure, always computing) and the **timing policy** (decides if the rule's verdict is currently visible).
- Default policy: **validate late, then eagerly** — suppress until first blur/submit, then clear-on-fix immediately after.
- **Submit marks every field touched** and re-runs every rule, regardless of what the user actually visited — this is what prevents silently-invalid submissions.
- Never gate submission with `disabled={!isValid}` alone — let submit fire, validate, and show errors.
- Errors render **beside their field**, always; a top-of-form summary is a supplement, never a replacement.
- Compute the full `errors` object once per render and derive both "show error under this field" and "is the form valid" from that single source — don't re-derive validity in two places.
- The rule/policy split is what makes Lesson 4's schema swap painless — only the rule source changes, the timing policy stays exactly as written here.
