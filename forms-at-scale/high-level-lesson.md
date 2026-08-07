# Forms at Scale — The Complete Mini-Course

> One self-contained pass through the whole ladder. Read straight through or jump to a Part when you want to drill one rung. This is written to be talked through out loud — ask me to expand any Part, quiz you further, or argue the other side of a tradeoff.

## How to use this

Forms at Scale is ten rungs, and they build on each other in a strict order: you cannot reason about autosave (Rung 8) without dirty state (Rung 2), and you cannot reason about the trust boundary (Rung 5) without a schema (Rung 4) to share. The whole guide compresses to two promises a well-built form keeps: **never let bad data through, and never lose the user's work.** Every rung below is a piece of keeping one of those two promises. Keep that frame in your head as you go — whenever a mechanism feels arbitrary, ask "which of the two promises is this protecting?" and it'll click.

Each Part below has the same shape: the **Handle** (the one-line compressed model), the mechanism explained in full, one worked example, and a few questions to check you can actually reconstruct the idea rather than recognize it.

---

## Part 1 — The Controlled Input

**Handle:** Wire an input's `value` to state and `onChange` back into it; if you break the loop, the field goes read-only — the screen is downstream of the truth, never the truth itself.

### The mechanism

Every form technique in this guide assumes one foundational fact: your application state, not the DOM, is the authoritative record of what a field contains. That's what "controlled" means. Think of a text input as a television, not a whiteboard. A whiteboard holds its own marks — you write directly on the surface and it remembers until erased. A television shows you whatever signal is currently being fed to it; change the channel and the picture changes, and if you try to draw on the glass with a marker, nothing happens to the actual broadcast.

An uncontrolled input is the whiteboard: the DOM node owns the text, and you only glance at it when you need to, typically via a ref at submit time. A controlled input is the television: your framework owns a piece of state, the input's `value` prop is wired directly to it, and when the user types, the browser doesn't just update the input — it fires an `onChange` event, your code decides what the new state should be, and only then does the input re-render to reflect that decision.

Walk through what happens on a single keystroke, in order, because the order is the whole lesson. First, the browser applies the keystroke to the actual DOM node — this part is unavoidable, it's how native inputs work, and it happens before your code ever runs. Second, your framework's event system catches that native change and calls your `onChange` handler, handing you the new value the DOM just produced. Third, your handler decides what the *next* state should be — usually just "keep what was typed," but sometimes something transformed, like stripping non-digit characters from a phone number or forcing uppercase. Fourth, a re-render fires, and the `value` you're now passing down gets written back into the DOM node, overwriting whatever the browser had provisionally put there.

That fourth step is the one beginners don't expect: the DOM's own edit is provisionally applied and then immediately overwritten by whatever your state says it should be. Most of the time state says "yes, keep it," so the overwrite is invisible. But this is exactly the mechanism that lets you clamp or transform input — you can compute a *different* value than what was literally typed, and the DOM will snap to your version, not the browser's raw one.

Why does this matter enough to be Rung 1 of ten? Because the moment you need the field's value for anything beyond "read it once at submit" — live validation, a disabled-until-valid submit button, mirroring one field into another, input masking — you need that value to live somewhere programmable. The DOM is not programmable in that sense; state is. Every later rung in this guide — dirty tracking, validation timing, schema resolvers, autosave — assumes field values already live in state. None of it is buildable on top of an uncontrolled field, because there's nowhere for those later mechanisms to read from or write to.

There's a companion rule worth knowing: your framework decides whether an input is controlled by checking, on the very first render, whether `value` is defined. If you seed state as `undefined` and later set it to a real string, you've flipped the input from uncontrolled to controlled mid-lifecycle, and most frameworks will warn about this loudly because it can cause inconsistent cursor position and event timing. The fix is boring: always seed controlled state with the empty value of the correct type — `""` for text, `false` for a checkbox, `[]` for a multi-select. Never `undefined`, never `null`.

### Worked example

```jsx
function ControlledEmail() {
  const [email, setEmail] = useState(""); // seeded "", never undefined

  return (
    <input
      value={email}
      onChange={(e) => setEmail(e.target.value)}
      name="email"
    />
  );
}
```

The diagnostic test for whether you actually understand this, not just pattern-matched it: temporarily change `onChange` to `() => {}` — do nothing. Run it. The field doesn't lag or feel sluggish, it goes completely dead. Every keystroke: DOM updates provisionally, re-render fires, and the *unchanged* old state gets slammed back into the node, silently erasing what was just typed, every single time. That frozen field is the entire lesson compressed into one observable fact — the DOM never wins against state in a controlled input.

One more habit worth internalizing here because it recurs at Rung 10: store numeric-looking values as strings in state, not as numbers. If a user types "1." into a field backed by `Number(e.target.value)`, `Number("1.")` evaluates to `1`, and the re-render will silently eat the trailing decimal point they just typed. Keep the raw string in state; convert to a number only at the moment you actually need one — submit time, or a derived calculation — and let the input's `type` attribute plus your validation layer handle numeric constraints instead.

### Self-quiz

1. A "Clear" button calls `setEmail("")` but the field visibly doesn't clear. What's the most likely wiring mistake?
2. Why does storing a numeric field as a string in state produce a better typing experience than storing it as a `Number`?
3. You seed a field's state as `undefined` and later set it to a string once the user starts typing. What warning does this trigger, and why does the framework care?

---

## Part 2 — Field State Beyond the Value

**Handle:** The value is *what* they typed; dirty and touched are *how far they've come* and *whether they've left* — errors and autosave both key off the journey, not the value.

### The mechanism

A field's current value is not sufficient information to build a good form. You need two more pieces of metadata per field, and they answer two different questions.

**Dirty** answers: has this field changed from where it started? Crucially, dirty is not "did a keystroke ever land here." It's computed as current-value-compared-against-*initial*-value. Type a character into an empty field and delete it again, and the field is dirty for a moment and then clean again — because the comparison is always against the snapshot you took when the form first loaded (or was reset), not against some "has this ever been touched" flag that only ever turns on. This distinction matters enormously for unsaved-changes warnings: if dirty were sticky, a user who typed something and then undid it would still get a "you have unsaved changes" prompt on navigating away, which is both wrong and annoying.

**Touched** answers a completely different question: has the user visited this field and left it? Concretely, this is usually tracked by listening for the field's `onBlur` event and flipping a boolean the first time it fires. Touched has nothing to do with whether the value changed — a user can tab through a field without typing anything and it becomes touched, or they can paste a value in and leave without ever technically "touching" it in some implementations, depending on how you wire the listener.

Why do you need both, separately, rather than one flag? Because they drive two different downstream systems. **Touched drives error timing** (this becomes the entire subject of Rung 3): you generally don't want to flash a "required" error while someone is still filling in a field for the first time — that's read as the form scolding them mid-thought. The mature pattern waits until a field has been visited and left (touched) before showing its first error. **Dirty drives persistence and unsaved-changes detection** (this becomes Rung 8): autosave only needs to fire for fields that have actually changed since the last save, and a "leave this page without saving?" prompt should only appear when something is actually dirty — not just because a field was clicked into and out of.

There's a third piece, focused, which is simpler: is this field the one currently receiving keyboard input right now? This one is mostly useful for styling (highlighting the active field) and for suppressing certain UI, like not showing a field's error while it's actively focused even if it's both dirty and touched from a previous round.

One more capability that falls directly out of tracking dirty correctly: a proper **reset**. If you know each field's initial value and you're tracking dirty/touched per field, resetting the form means snapping every field's current value back to its initial value and clearing dirty/touched back to their starting state — not just blanking every field to empty, which is wrong if the form was pre-populated with existing data (an edit form, not a create form).

### Worked example

```jsx
function useFieldState(initialValue) {
  const [value, setValue] = useState(initialValue);
  const [touched, setTouched] = useState(false);

  const dirty = value !== initialValue; // computed, not stored — always fresh

  return {
    value,
    dirty,
    touched,
    onChange: (e) => setValue(e.target.value),
    onBlur: () => setTouched(true),
    reset: () => {
      setValue(initialValue);
      setTouched(false);
    },
  };
}
```

Notice `dirty` isn't its own piece of `useState` — it's derived fresh on every render by comparing current to initial. That's deliberate: if you stored dirty as a separate boolean you'd have to remember to update it in every place value changes, and it would drift the moment you missed one. Computing it as a comparison means it can never be wrong relative to the two values it depends on.

### Self-quiz

1. A user types a character into a field, then immediately backspaces it out. Is the field dirty? Why or why not — and what would break if dirty were implemented as a sticky "ever changed" flag instead?
2. Give one concrete UI behavior that should key off `touched` and one that should key off `dirty`, and explain why swapping them would produce a worse experience.
3. Why is it usually a mistake to store `dirty` as its own `useState` boolean rather than compute it from `value !== initialValue` on every render?

---

## Part 3 — Validation and the Timing of Errors

**Handle:** Validate late, then eagerly — silent until blur, loud once wrong, and always re-checked on submit; the rule is easy, the *timing* is the craft.

### The mechanism

Validation splits into two halves, and beginners generally only see one. The easy half is the rule itself: this field is required, this must look like an email, this string must be at least eight characters. Writing the rule is mechanical. The hard half — the one that separates a form that feels helpful from one that feels hostile — is deciding *when* to surface the result of that rule to the user.

Here's the failure mode that motivates the whole rung: if you validate on every keystroke from the first character, typing "a" into an email field immediately shows "invalid email," and the user is being told they're wrong before they've finished the thought they were in the middle of expressing. This is sometimes called the premature-error anti-pattern, and it's the single most common thing that makes a form feel like it's yelling at you.

The mature pattern — and this is where Rung 2's `touched` flag pays for itself — has two phases per field. **Phase one, before the field has ever errored:** don't validate live at all while the user is filling it in for the first time. Validate on blur, using `touched` to know the field has actually been left. This means the first error a user sees for any given field appears only once they've moved on from it, never mid-keystroke. **Phase two, after the field has errored once:** switch that field to revalidate on every change from then on, so that as soon as the user starts correcting the mistake, the error clears in real time rather than sticking around, stale, until they blur again. This is the detail that makes validation feel responsive instead of laggy — you only get eager, on-every-keystroke feedback *after* you've already shown the user there's a problem to fix.

There's a rule that overrides all of the above, and it's non-negotiable: whatever the interaction pattern per field, you validate the *entire* form again at submit time, unconditionally. The reason is simple — a field the user never touched (so it never got a blur-triggered check) can still be invalid, most commonly an empty required field they skipped entirely. If your only trigger for validation is blur, an untouched-but-invalid field slips through silently until submit forces a full sweep. Submit-time validation isn't a courtesy re-check, it's the only place you can guarantee full coverage.

Placement is the other half of "timing" in a broader sense — not *when* an error appears but *where*. An error message needs to render adjacent to the field it describes, not in a summary far away, because the user's eye and cursor are already at that field when the error becomes relevant. (Rung 7 builds a full accessibility layer on top of this placement — associating the message programmatically, not just visually.)

### Worked example

```jsx
function useValidatedField(initialValue, validate) {
  const [value, setValue] = useState(initialValue);
  const [touched, setTouched] = useState(false);
  const [hasErroredOnce, setHasErroredOnce] = useState(false);

  const error = validate(value);

  // Show the error only if: touched (blur happened) and there is one,
  // OR we've already shown one before (now revalidate eagerly).
  const shouldShowError = (touched || hasErroredOnce) && Boolean(error);

  function onChange(e) {
    setValue(e.target.value);
  }

  function onBlur() {
    setTouched(true);
    if (validate(value)) setHasErroredOnce(true);
  }

  return { value, error: shouldShowError ? error : null, onChange, onBlur };
}
```

The `hasErroredOnce` flag is doing the real work here: once true, the field behaves like a live-validating field on every keystroke (because `error` is recomputed every render regardless, and `shouldShowError` now stays true as long as `error` is truthy), but before it's true, nothing shows until blur. That asymmetry — silent-then-blur, then loud-and-live — is the entire craft of this rung in four lines.

### Self-quiz

1. Why does validating on every keystroke from the very first character tend to make a form feel worse, even though the validation logic itself is correct?
2. A field switches from "only show errors on blur" to "show errors live" — under what condition does that switch happen, and why is the switch one-directional (it doesn't switch back)?
3. A required field is never focused or touched by the user at all. What's the only validation trigger guaranteed to catch that it's empty, and why can't blur-based validation alone catch it?

---

## Part 4 — Schema-Driven Validation

**Handle:** Stop scattering rules across handlers — describe valid *once* as data, and derive validation and types from the same source so they can't drift.

### The mechanism

Once a form grows past a handful of fields, hand-writing validation logic inside individual `onChange` and `onBlur` handlers stops scaling. The rules become impossible to see all at once — you can't answer "what makes this form valid?" by reading any single file, because the answer is smeared across a dozen event handlers, each with its own slightly-different-looking regex or bounds check. Worse, this scattering makes drift almost inevitable: one handler checks `min(8)` for a password, a similar field elsewhere in the app checks `min(6)`, and nobody notices because there's no single place that would make the inconsistency visible.

The fix is to lift every validation rule out of handler code and into a single declarative **schema** — a data structure (not imperative code) that describes both the shape of the form's data and the constraints each piece must satisfy. Zod, Yup, and Valibot are the common JavaScript libraries for this; JSON Schema is the language-agnostic equivalent. The schema says, in one place: `email` is a string that must look like an email; `age` is a number that must be at least 18; `password` is a string with a minimum length of eight characters and must contain at least one digit. All of it lives together, readable top to bottom.

Once you have a schema, the form no longer runs rules by hand — it hands the current values to the schema and receives back a structured result: either "valid" or a list of specific field-level errors. The piece of glue code that adapts a schema library's output into whatever shape your form library (React Hook Form, Formik, etc.) expects is called a **resolver** — most schema libraries ship an official resolver package for the popular form libraries, so you rarely write this glue by hand.

The genuinely compounding win, and the reason this rung matters beyond just "organize your code better," is that a well-built schema can also *emit static types*. In a TypeScript codebase, `z.infer<typeof schema>` gives you the exact TypeScript type that satisfies the schema, generated automatically. This means "what shape is the data" and "what makes the data valid" stop being two artifacts you maintain by hand and keep in sync — they become one artifact you derive both facts from. Add a field to the schema and your form's type updates automatically; there's no second place to remember to update, because there is no second place.

This schema is also not a client-only concept — it's the exact artifact you'll share across the network boundary in Rung 5, so building it well here pays off twice.

### Worked example

```ts
import { z } from "zod";

const signupSchema = z.object({
  email: z.string().email("Enter a valid email address"),
  password: z.string().min(8, "Password must be at least 8 characters"),
  age: z.number().min(18, "Must be 18 or older"),
});

// One artifact, two derived facts:
type SignupInput = z.infer<typeof signupSchema>; // the type
// signupSchema itself is the validator, via a resolver in the form library
```

```tsx
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";

function SignupForm() {
  const { register, handleSubmit, formState: { errors } } = useForm<SignupInput>({
    resolver: zodResolver(signupSchema),
  });
  // errors.email, errors.password, errors.age are now populated automatically
  // by re-running signupSchema against current values — no hand-written rules.
}
```

Compare this to Rung 3's `useValidatedField`, which took a `validate` function you wrote by hand per field. Schema-driven validation replaces that hand-written function with one shared schema object that every field pulls from — the timing logic from Rung 3 (validate on blur, then live) still applies, it's just now driven by a resolver instead of bespoke per-field functions.

### Self-quiz

1. What specific problem does scattering validation rules across individual `onChange`/`onBlur` handlers create as a form grows to dozens of fields, beyond just "it's more code"?
2. What is a resolver's job, concretely, in the pipeline from "schema" to "a form library shows an error under a field"?
3. Why does deriving a TypeScript type from the schema (rather than writing the type and the schema separately) prevent an entire category of bug? Name the bug it prevents.

---

## Part 5 — The Trust Boundary

**Handle:** The client says "looks fine, go"; the server says "is fine, committed." Share the schema so they agree, and always have a path to paint a server's "no" back onto the field that earned it.

### The mechanism

Internalize this fact first, because everything else in this rung follows from it: **client-side validation is a courtesy, and server-side validation is the only real guarantee.** Anything running in a user's browser can be bypassed. Someone can open devtools and call your submit function directly with a crafted payload that skips every `onChange` handler you wrote. They can disable JavaScript entirely and the raw HTML form still POSTs. An old cached app build can keep talking to a server whose rules have since tightened. None of this requires a malicious actor in a hoodie — it's just the normal shape of how browsers and networks work. Your client validation simply isn't in the request path the moment someone calls the endpoint directly.

This creates a real tension with a second, equally true principle: you don't want to write every rule twice, because duplicated logic drifts — someone bumps the server's password-length rule from 8 to 12 characters, forgets the client copy, and now users pass client validation, submit, and get a confusing server rejection for a rule they were never shown.

The resolution isn't "trust the client a little" — there's no safe partial trust here. The resolution is **schema sharing**: both sides still validate completely independently, every single time, but both run against the *same* schema definition, so there's exactly one place the rule is written down. In a full-stack TypeScript codebase (a monorepo, Next.js API routes) this is close to free — put the Zod schema in a shared package both the client form and the server route import. In a split-stack app where client and server are different languages, you can't literally import the same object, but you can still share the *specification*: generate both sides from one JSON Schema/OpenAPI document, or keep one side as the source of truth and run a contract test that fails CI the moment the two definitions diverge on a shared set of test payloads.

Even with a perfectly shared schema, the server will still reject things the client waved through, because some rules structurally cannot be checked client-side — they need data or secrets only the server has. Is this email already registered? Has this coupon expired since page load? Is this SKU still in stock? These require a database round trip or business logic the browser has no access to. So the real deliverable of this rung isn't "share the schema" — it's building a reliable pipe for the errors that can *only* be discovered server-side to travel back across the network and land on exactly the field they belong to, indistinguishably from a client-side error.

The convention that makes this pipe work is a structured **422 Unprocessable Entity** response — distinct from 400 (the request was malformed, couldn't even be parsed) and 500 (the server broke). A 422 means "I understood your request perfectly, but these specific values are invalid," and its body carries a list of `{ path, message }` pairs, where `path` uses the exact same dot-notation your form library uses for field names (`billingAddress.zip`, not `billing_address.zip` — a casing or naming mismatch here is the single most common bug in this territory, because the error just silently fails to land on any field). On the client, you catch a 422 and call your form library's `setError(path, { message })` for each entry, landing it in the exact same slot a client-side Zod error would have used. Everything else — 401/403 (auth problem, redirect, don't touch the form), 500 or a network failure (show a generic retry banner, but never clear what the user typed) — needs to be branched separately, because mapping a 500 onto form fields as if it were a validation error teaches the user the wrong lesson about what went wrong.

### Worked example

```ts
// Shared schema — imported by both the API route and the React form.
export const signupSchema = z.object({
  email: z.string().email("Enter a valid email address"),
  password: z.string().min(8, "Password must be at least 8 characters"),
});
```

```ts
// Server route — re-validates independently, never trusts the client.
export async function POST(req: Request) {
  const parsed = signupSchema.safeParse(await req.json());
  if (!parsed.success) {
    const errors = parsed.error.issues.map(i => ({ path: i.path.join("."), message: i.message }));
    return Response.json({ errors }, { status: 422 });
  }
  const existing = await findUserByEmail(parsed.data.email); // server-only check
  if (existing) {
    return Response.json(
      { errors: [{ path: "email", message: "This email is already registered" }] },
      { status: 422 }
    );
  }
  const user = await createUser(parsed.data);
  return Response.json({ user }, { status: 201 });
}
```

```ts
// Client — maps a 422 back onto the same fields client-side errors use.
if (res.status === 422) {
  const { errors } = await res.json();
  for (const err of errors) setError(err.path, { type: "server", message: err.message });
  return; // form values untouched — user fixes one field, resubmits
}
```

The uniqueness check (`findUserByEmail`) is the clearest possible illustration of why client-only validation can never be sufficient: no schema, however well shared, can tell the browser whether a given email is already in a database it has no access to.

### Self-quiz

1. Why is client-side validation insufficient even in a codebase where the client and server literally import the identical schema object?
2. A server error comes back with `path: "billing_address.zip"` but the client form field is registered as `billingAddress.zip`. What happens to that error, concretely, and how would you catch this mismatch before it reaches production?
3. Why does a 400 response need different client-side handling than a 422, even though both mean "something's wrong with the request"?

---

## Part 6 — Async and Dependent Fields

**Handle:** Async validation is a tiny distributed system — debounce, cancel, ignore stale answers; dependent fields are a tiny spreadsheet — some cells are computed from others. Keep both in the model, not the markup.

### The mechanism

Two complications tend to arrive together once a form is doing real work, and they're worth separating cleanly because they fail in different ways.

**Async validation** is any validity check that can only be answered by the server, in real time, as the user types — is this username available, is this promo code still valid. The moment you introduce this, you've quietly imported a handful of distributed-systems problems into a text field. First: **debounce**. If you fire a network request on every keystroke, you're sending a request per character typed, which is wasteful and also produces a stream of out-of-order responses landing back at unpredictable times. The fix is to wait for a short pause in typing (150–500ms is typical) before firing the check, so a burst of five keystrokes produces one request, not five.

Second: **cancellation**. Even with debouncing, a user can still trigger a new check before the previous one has returned — they type, pause long enough to fire a request, then keep typing before that response arrives. If you don't actively cancel the stale request (via `AbortController` in the browser, or an equivalent cancellation token), it's still in flight and can complete *after* the newer request, and if you don't guard against that, the stale response's stale data can silently overwrite the newer, more correct state. This is the classic **race condition** in miniature: "last request wins" is not automatically true just because it started first — you need to explicitly ignore any response that isn't for the most recent request you fired, typically by tagging each request with an incrementing counter or the debounced value itself and checking on arrival that it still matches current state.

**Dependent fields** are the second cluster, and they're a different kind of problem: fields whose validity, visibility, or contents depend on the value of another field. This splits into three flavors. **Cross-field validation** is a rule spanning two or more fields — confirm-password must equal password, an end date must be after a start date. **Conditional fields** appear or disappear based on another field's value — selecting "Other" in a dropdown reveals a free-text box that wasn't there a moment ago, and that box typically becomes required only while it's visible. **Derived fields** have their *options*, not just their visibility, computed from another field — picking a country repopulates a state/province dropdown with that country's actual subdivisions.

The discipline that keeps all three flavors maintainable is the same: put the dependency logic in the schema or the model layer, not smeared across `onChange` handlers in the view. A cross-field rule belongs in the schema as a `.refine()` (Zod) or equivalent that has access to the whole object, not as an ad-hoc comparison inside one field's blur handler. A conditional field's "is this required right now" logic belongs in a schema that branches on the other field's value (a discriminated union, or a conditional refine), not as a JSX ternary that happens to also gate the validation separately — because the moment the JSX condition and the validation condition are two different pieces of code, they can drift, and you get a field that's visually hidden but still required, or visible but not actually validated.

### Worked example

Debounced, canceled, stale-safe async username check:

```ts
function useUsernameCheck(username) {
  const [status, setStatus] = useState("idle"); // idle | checking | available | taken

  useEffect(() => {
    if (!username) { setStatus("idle"); return; }
    setStatus("checking");
    const controller = new AbortController();

    const timer = setTimeout(async () => {
      try {
        const res = await fetch(`/api/check-username?u=${username}`, { signal: controller.signal });
        const { available } = await res.json();
        setStatus(available ? "available" : "taken"); // only runs if not aborted
      } catch (e) {
        if (e.name !== "AbortError") setStatus("idle"); // real failure, not a cancellation
      }
    }, 400); // debounce window

    return () => {
      clearTimeout(timer);       // cancels a not-yet-fired request
      controller.abort();        // cancels an already-in-flight one
    };
  }, [username]); // re-runs — and cleans up the previous run — on every new value

  return status;
}
```

The cleanup function returned from `useEffect` is doing double duty: it clears the debounce timer if the user typed again before it fired, *and* it aborts the actual in-flight fetch if one was already sent. Both are forms of "cancel the stale attempt" — one before the request left, one after.

Cross-field validation in the schema (Rung 4 machinery, applied to this rung's problem):

```ts
const schema = z.object({
  password: z.string().min(8),
  confirmPassword: z.string(),
}).refine(data => data.password === data.confirmPassword, {
  message: "Passwords must match",
  path: ["confirmPassword"], // pins the error to the right field
});
```

### Self-quiz

1. You've debounced an async username check to 400ms, but you're still seeing the "taken" state briefly flash after the user has already fixed the username and it should show "available." What's missing, and which of debounce/cancel/stale-check fixes it?
2. Why should a conditional field's "is it required" logic live in the schema rather than as a separate JSX condition that happens to look consistent with the validation right now?
3. Name the three flavors of dependent field and give a one-sentence example of each that's different from the ones used in this lesson.

---

## Part 7 — Accessible Errors and Focus

**Handle:** Red text is not an error message to a screen reader — associate it, mark the field invalid, announce it in a live region, and send focus to the first failure on submit.

### The mechanism

A form is the densest interactive surface most apps have, and it's also where accessibility failures are most common and most consequential — a user who can't operate a form can't complete the task the whole page exists for. The platform already gives you a contract for this; the work is honoring it deliberately rather than accidentally breaking it with convenient-looking shortcuts.

Start with the **label**. Every control needs a real, programmatically associated `<label>` — either wrapping the input or connected via a matching `htmlFor`/`id` pair. A floating placeholder that visually *looks* like a label is not one: it disappears the moment the user types, it isn't announced the same way by assistive technology, and it fails color-contrast requirements in many implementations. If a screen reader user tabs into a field with only a placeholder, they may hear nothing informative about what the field is for at all.

Next, the error message itself needs two separate things wired up, and it's easy to do one and forget the other. First, **`aria-describedby`** on the input, pointing at the `id` of the element containing the error text — this is what makes a screen reader read the error message aloud when the field receives focus, the same way a sighted user's eye catches the red text next to the box they just tabbed into. Second, **`aria-invalid="true"`** on the input itself while it has an error — this is a separate signal that announces the field's *state* ("invalid") as opposed to just its associated text; a sighted user gets both signals for free (red border and red text), a screen-reader user gets nothing unless both are wired.

Then there's the problem of errors that *appear* dynamically, after the page has already loaded and been read. If a field fails validation on blur and a new error paragraph gets inserted into the DOM, a sighted user's eye is drawn to the new red text automatically. A screen-reader user is told absolutely nothing unless that new content is inside a **live region** — an element marked `aria-live="polite"` (or `role="alert"`, which behaves like an assertive live region) that assistive technology monitors for changes and announces automatically, without the user needing to have their focus anywhere near it. Skipping this is the single most common way a form that "looks accessible" (labels present, aria-invalid present) still fails a real screen-reader user, because static analysis of the markup can't tell you whether a dynamically-inserted error actually gets spoken.

Finally, **focus management on failed submit**. If a user submits a 40-field form and three fields are invalid, the default browser behavior — nothing happens, the page just doesn't navigate — leaves a keyboard or screen-reader user with no idea anything went wrong, let alone where. The fix is to deliberately move focus, either to the first invalid field directly, or to an **error summary** element placed at the top of the form that lists every failure with a link to jump to each one (this pattern scales better once you're past three or four errors, because moving focus to only the first of many hides the rest until each is individually fixed and resubmitted). Related controls that form a logical group — a set of radio buttons, an address's street/city/zip cluster — should be wrapped in `<fieldset>` with a `<legend>` describing the group, which gets announced once when a screen reader enters the group rather than needing to be repeated on every individual control.

### Worked example

```jsx
function EmailField({ value, error, onChange, onBlur }) {
  const errorId = "email-error";
  return (
    <div>
      <label htmlFor="email">Email</label>
      <input
        id="email"
        value={value}
        onChange={onChange}
        onBlur={onBlur}
        aria-invalid={Boolean(error)}
        aria-describedby={error ? errorId : undefined}
      />
      {error && (
        <p id={errorId} role="alert">
          {error}
        </p>
      )}
    </div>
  );
}
```

`role="alert"` here is doing the live-region job — when this `<p>` mounts (i.e., the error appears), assistive tech announces its content immediately, without the user's focus needing to be on it. Pair this with focus management on submit:

```js
function onInvalidSubmit(errors) {
  const firstErrorField = Object.keys(errors)[0];
  document.getElementById(firstErrorField)?.focus(); // send focus to it directly
}
```

### Self-quiz

1. A field has a red-bordered input and red error text below it, and both are visually correct. What two `aria-*` attributes might still be missing, and what does each one add that the visual styling alone doesn't communicate to a screen reader?
2. Why does a `role="alert"` (or `aria-live`) matter specifically for errors that appear *after* the page has already loaded, as opposed to errors present in the initial markup?
3. For a form with a dozen invalid fields on submit, why might an error summary at the top be a better focus target than jumping straight to the first invalid field?

---

## Part 8 — Never Lose the User's Work

**Handle:** Dirty means unsaved; unsaved means at-risk. Autosave the recoverable parts locally *and* remotely, guard the exits, and know what you must never persist.

### The mechanism

This rung is the second of the guide's two founding promises made concrete. Long forms get abandoned mid-fill constantly — a tab gets closed by accident, a laptop dies, a phone call interrupts, the browser crashes, a user backs out to check something and loses the page. None of these are edge cases at real scale; they're the normal lifecycle of anyone filling out a form longer than a couple of fields.

The mechanism is to wire Rung 2's `dirty` state into a persistence pipeline: a **debounced autosave** that writes the in-progress form to somewhere durable, without saving on every single keystroke (which would be both wasteful and, for a server round trip, laggy). Debouncing here works the same way it does for async validation in Rung 6 — wait for a pause in activity, then write.

There are two tiers of "durable," and they solve different failure modes. **Local** persistence — `localStorage` or IndexedDB — is instant and works completely offline; it protects against a crash, an accidental tab close, or a browser restart, but it's tied to one device and one browser profile. **Server** persistence — a drafts endpoint that periodically PATCHes the in-progress state — is slower and requires connectivity, but it's what lets a user start a form on their phone and finish it on their laptop, or recover after they've switched machines entirely. A well-built long form typically does both: local as the fast, always-available safety net, server as the durable, cross-device backstop.

On the user's return — a fresh page load where a draft already exists — you offer to **recover** it rather than silently either discarding it or silently force-restoring it without asking; either extreme surprises the user. The typical pattern is a small banner: "You have an unfinished draft from 20 minutes ago — restore it?" with an explicit choice.

You also need to **guard navigation actively**, not just persist passively. A `beforeunload` browser event can prompt "leave this page? changes may not be saved" when the tab is being closed or the URL is being changed externally, and an in-app equivalent — intercepting an in-app "back" or "cancel" click while the form is dirty — catches the case `beforeunload` can't (in-app router navigation doesn't trigger a native browser unload event). Both guards should be conditioned on `dirty`, not on "form exists" — you don't want to nag a user who hasn't typed anything.

The genuinely hard parts of this rung are the ones that don't have a mechanical answer and require judgment. **What not to persist:** never write a password field into a draft, local or server — if a browser's localStorage is ever compromised or a server draft table is ever leaked, you don't want plaintext passwords sitting in either. Similarly, never try to serialize raw file bytes into a draft (this reappears at Rung 9, where the fix is storing a reference instead). **Reconciliation:** if a local draft and a server draft both exist and disagree — the user edited on their phone, then opened the same form on their laptop before the phone's changes synced — you need a strategy, whether that's "most recent timestamp wins," "ask the user," or "merge field by field," and picking wrong silently loses one side's work. **Staleness:** a draft from six months ago, against a form whose schema has since changed (a field was removed, a field became required that wasn't before), may no longer be safe to blindly restore — you generally want an expiry window and/or a validation pass against the *current* schema before offering an old draft back, rather than trusting it unconditionally.

### Worked example

```ts
function useAutosave(values, dirty, saveFn, delayMs = 800) {
  useEffect(() => {
    if (!dirty) return; // never write when nothing has changed
    const timer = setTimeout(() => {
      localStorage.setItem("draft:signup", JSON.stringify(values));
      saveFn(values); // also fire the server-side save, independently debounced
    }, delayMs);
    return () => clearTimeout(timer); // debounce: cancel a stale pending write
  }, [values, dirty, saveFn, delayMs]);
}

// On mount: offer recovery, but only within a sane staleness window.
function loadDraftIfFresh(maxAgeMs = 1000 * 60 * 60 * 24) { // 24h
  const raw = localStorage.getItem("draft:signup");
  if (!raw) return null;
  const { savedAt, values } = JSON.parse(raw);
  if (Date.now() - savedAt > maxAgeMs) return null; // too stale, don't offer it
  return values;
}
```

```jsx
// Navigation guard, gated on dirty — not on "the form exists."
useEffect(() => {
  function handler(e) {
    if (!dirty) return;
    e.preventDefault();
    e.returnValue = ""; // required for the native prompt to appear in most browsers
  }
  window.addEventListener("beforeunload", handler);
  return () => window.removeEventListener("beforeunload", handler);
}, [dirty]);
```

### Self-quiz

1. Why does autosave key off `dirty` rather than firing on a fixed timer regardless of whether anything changed?
2. Give one concrete reason a form needs *both* local and server-side draft persistence rather than just one or the other.
3. A user has a six-month-old local draft for a form whose schema has since added a new required field. What could go wrong if you silently restore it without checking staleness or re-validating against the current schema?

---

## Part 9 — Wizards, Files, and the Submission Lifecycle

**Handle:** Completing a big form is a transaction, not a click — steps resume, files upload ahead and reference in, and submit is idempotent, un-double-clickable, and *recoverable* when it fails.

### The mechanism

At real size, a form stops being one page with one submit button and becomes a multi-part transaction that can pause and fail partway through. Three concerns converge here, and each has a specific, non-obvious correct shape.

**Wizards are navigation over one model, not N separate forms.** The most common mistake in a homegrown multi-step form is scoping the form state *to each step component* — step 2 mounts, creates its own local form state, and the moment the user goes back to step 1 and returns, step 2 has forgotten everything it had. The correct shape: the schema-driven form instance from Rung 4 is created *once*, above the step router, and each step is just a *view* into a slice of that one instance's fields. Step navigation (which step is active, which steps are unlocked) is orthogonal state — it can even live in the URL, which is what makes a wizard resumable across a page refresh or a shared link.

**Per-step validation is a subset of the one schema, not a separate schema per step.** You gate "click Next" by validating only the fields belonging to the current step — a `schema.pick({...})` in Zod terms — against current values. But this is a UX gate, not the source of truth: the *full* schema, including any cross-field rules that span multiple steps, must run again at final submit. A field a user "passed" on step 2 can be invalidated by something they entered later on step 5 (household size on step 2, dependents on step 5, where dependents can't exceed household size minus one) — trusting per-step gates alone lets that combination slip through undetected.

**Resumability means both field state and step position survive a reload**, not just the data. This extends Rung 8's autosave with one more piece: persist the current step index or slug alongside the draft, and on load, restore both together. A form that restores your typed values but dumps you back on step 1 has technically "saved your data" while completely failing the actual promise of resumability — you still have to re-click through every prior screen to get back to where you were.

**File fields are a two-phase commit, not a form field like any other.** The naive approach — hold a raw `File` object in form state, upload it only at final submit — breaks in two ways. First, a `File` object cannot be serialized into localStorage or a JSON draft, so it can't survive the autosave-and-reload cycle Rung 8 built; a refresh silently loses it or crashes. Second, bundling a multi-megabyte upload into the same request as the rest of the form data means one slow or failed upload blocks an otherwise-perfectly-valid submission. The fix: **upload eagerly, the moment the file is selected**, to a dedicated upload endpoint (often a presigned URL straight to storage), and store only the resulting *reference* — an ID, a filename, a URL — in the form's actual model. That reference is plain serializable data and survives autosave exactly like a text field would. The upload itself gets its own tiny local state machine (idle → uploading with progress → uploaded, or → failed with a retry option) scoped to that one field, entirely independent of overall form submission.

**Submission needs to be idempotent and double-submit-proof by construction, not by discipline.** Disabling the submit button while a request is in flight stops a double *click* but not a double *request* — a flaky network retry, or a user force-refreshing right as the response is landing, can still fire the underlying operation twice. The robust pattern: generate an **idempotency key** (a UUID) the moment the user first initiates a submission attempt, persist it alongside the draft, and reuse the *same* key on every retry of that same logical attempt — never mint a fresh one just because the previous attempt seemed to fail, because "seemed to fail" might actually mean "succeeded, but the response got lost in transit." The server treats that key as a dedup token: the first request with a given key processes normally and records its result; any later request with the same key gets back the *original* result without reprocessing, guaranteeing no duplicate charge, no duplicate account, no duplicate order.

Finally, a submission's failure needs a landing state that isn't "back to a blank form." There are three real outcomes: success (clear the draft, confirm), a 422 field-level failure (map errors back onto fields *and* jump the user to the step containing the offending field — this is Rung 5's trust-boundary machinery, reused here), or an infrastructure failure like a timeout or being offline (keep the draft and the idempotency key exactly as they are, show a retry affordance, and never optimistically clear form state before success is actually confirmed).

### Worked example

```ts
// One idempotency key, minted once per attempt, reused across every retry.
function useSubmission() {
  const idempotencyKey = useRef(crypto.randomUUID());
  const inFlight = useRef(false);
  const [outcome, setOutcome] = useState(null);

  async function submit(values) {
    if (inFlight.current) return; // guards the handler itself, not just the button
    inFlight.current = true;
    try {
      const res = await fetch("/api/applications", {
        method: "POST",
        headers: { "Idempotency-Key": idempotencyKey.current },
        body: JSON.stringify(values),
      });
      if (res.ok) { setOutcome({ kind: "success" }); return; } // only success clears the draft
      if (res.status === 422) {
        setOutcome({ kind: "fieldErrors", errors: (await res.json()).errors });
        return; // draft stays intact — user jumps to the offending step
      }
      setOutcome({ kind: "retryable" }); // 5xx: draft and key both stay intact
    } catch {
      setOutcome({ kind: "retryable" }); // network failure: same — never regenerate the key
    } finally {
      inFlight.current = false;
    }
  }
  return { submit, outcome };
}
```

The file field's eager upload, reduced to its essential shape:

```ts
async function handleSelect(file, onReferenceStored) {
  const body = new FormData();
  body.append("file", file);
  const res = await fetch("/api/uploads", { method: "POST", body });
  const { fileId } = await res.json();
  onReferenceStored({ fileId, filename: file.name }); // reference goes into form state — not the File object
}
```

### Self-quiz

1. Why does scoping each wizard step's form state to that step's own component (rather than one shared instance above the router) break on back-navigation specifically?
2. A `File` object can't be put directly into autosaved draft state. What's the two-part fix, and what does the form's "value" for that field actually become?
3. Disabling the submit button while a request is in flight prevents a double click. What failure mode does it *not* prevent, and what two-part mechanism (client + server) closes that gap?

---

## Part 10 — Forms at Scale

**Handle:** Big forms lag because everything re-renders on every key — isolate what re-renders, then compose schema, validation, persistence, a11y, and submission into one system you can defend field by field and tradeoff by tradeoff.

### The mechanism

The capstone rung has two halves: a specific, well-known performance problem, and the architectural judgment to hold everything from Rungs 1 through 9 together as one coherent system.

**The performance problem, precisely stated:** a naive controlled form — Rung 1's pattern, applied literally to every field of a forty-plus-field form, all backed by one shared piece of state — re-renders *the entire form* on every single keystroke in any one field. This isn't a vague "big forms are slow" intuition; it's a direct, mechanical consequence of how Rung 1 works. Every keystroke calls a setter, the setter updates the state object the whole form subscribes to, and the whole tree re-renders because React (or your framework's equivalent) can't know that only one field's slice of that object actually changed unless you tell it so explicitly. At five fields, this is imperceptible. At forty, especially if any of those fields do expensive work on render (formatting, a derived calculation, a large list), typing starts to visibly lag behind keystrokes.

There are several levers to fix this, and they trade against each other rather than one being strictly best. **Field-level subscriptions** mean each field component subscribes only to its own slice of form state, so a keystroke in field 12 only re-renders field 12, not fields 1 through 40 — this is the mechanism libraries like React Hook Form and Formik's `useField` are built around internally. **Uncontrolled, ref-based models** go a step further: rather than storing every keystroke in reactive state at all, the value lives in the DOM (Rung 1's "uncontrolled" pattern) and is only read out — via refs — when something actually needs it (a submit, a cross-field validation trigger). This is react-hook-form's core trick, and it's why it can register hundreds of fields with near-zero re-render cost during typing; the tradeoff is that cross-field reactivity (a field whose *display* needs to update live based on another field's value) becomes more work to wire up, because you no longer get that "just read state" simplicity for free. **Render isolation** more generally — memoizing field components, splitting a form into independently-rendering subtrees — is the same idea at the component-architecture level rather than the state-management level. **Virtualization** matters specifically for forms with hundreds of *repeated* rows (a line-item table, not just many distinct fields) — render only the rows currently in the viewport, the same technique used for long lists generally.

The tradeoff worth being able to state explicitly in an interview or design review: uncontrolled/ref-based models buy you speed at the cost of making anything that needs a field's *live* value for cross-field reactivity (Rung 6) or eager validation feedback (Rung 3) more deliberate to wire — you have to explicitly opt a field back into "watched" behavior rather than getting it for free, because getting it for free is exactly the re-render cost you were trying to avoid.

**Above performance sits architecture judgment** — the second half of this capstone. Choosing a form library (roll-your-own vs. React Hook Form vs. Formik vs. TanStack Form vs. Final Form) for a given app, and being able to defend that choice, is itself a skill: roll-your-own makes sense for a two-field form where a library is overhead; React Hook Form's uncontrolled-by-default approach makes sense for large, performance-sensitive forms; Formik's more fully-controlled model trades some performance for a simpler mental model that's easier to reason about for teams less comfortable with refs. None of these choices is universally correct — the correct answer depends on form size, team familiarity, and how much cross-field reactivity the form actually needs.

The deeper form of mastery this rung is really testing for is composition: can you wire the schema (Rung 4) so that a single change flows automatically to the derived types, the client-side rules, and the server-side rules at once (Rung 5), while that same schema also drives per-step gating (Rung 9) and cross-field/async rules (Rung 6) — all without those systems fighting each other or duplicating logic. A form built this way is one where changing a single field's constraint in one file is sufficient, and every downstream system (validation, types, the trust boundary, the wizard gate) picks it up automatically. That's the actual finish line of the whole ladder: not "I know ten separate techniques," but "I can hold all ten as one system and explain, field by field, why each piece is shaped the way it is."

### Worked example

The re-render problem, made concrete — before and after field-level isolation:

```jsx
// BEFORE: every field re-renders on every keystroke anywhere in the form.
function NaiveForm() {
  const [values, setValues] = useState({ field1: "", field2: "", /* ...40 more */ });
  // Any setValues call anywhere re-renders this whole component and every child
  // that reads from `values`, regardless of which single field actually changed.
  return Object.keys(values).map(key => (
    <input
      key={key}
      value={values[key]}
      onChange={e => setValues(v => ({ ...v, [key]: e.target.value }))}
    />
  ));
}
```

```jsx
// AFTER: each field subscribes only to its own slice (the react-hook-form shape).
function IsolatedField({ name, control }) {
  const { field } = useController({ name, control }); // subscribes to `name` only
  return <input {...field} />;
  // A keystroke here updates internal, uncontrolled DOM state first (Rung 1's
  // uncontrolled pattern); react-hook-form only re-renders subscribers of `name`,
  // not the other 39 fields, and reads the DOM via refs when validation/submit needs it.
}
```

The "after" version is doing something structurally different from "before," not just wrapping the same pattern in a library: `values[key]` in the naive version means every field component reads from the *same* object, so React has no way to know field 12's re-render doesn't depend on field 1's change. `useController` scopes the subscription to one field name, so the library can (and does) skip re-rendering everything else.

### Self-quiz

1. Precisely, mechanically, why does a naive controlled form with forty fields re-render all forty on a single keystroke in one field — what specifically ties them together?
2. What does an uncontrolled/ref-based model trade away in exchange for near-zero re-render cost during typing, and which earlier rung's mechanism becomes harder to wire as a result?
3. You're asked to justify choosing React Hook Form over Formik for a 60-field intake form. What's the specific, defensible technical reason (not just "it's more popular")?

---

## Closing the loop

Ten rungs, two promises. Rungs 1–3 (controlled inputs, field metadata, validation timing) are the load-bearing foundation every later rung assumes exists. Rungs 4–6 (schema, trust boundary, async/dependent fields) are about correctness spanning the network — making sure "valid" means the same thing everywhere it's checked. Rungs 7–8 (accessibility, never losing work) are the two promises made explicit: everyone can operate the form, and nobody's effort evaporates. Rung 9 (wizards, files, submission) is what happens when a form gets big enough to become a transaction instead of a page. Rung 10 (scale) is holding the whole thing at once, fast, and being able to explain every piece.

If you can walk someone through why Rung 8's autosave depends on Rung 2's dirty tracking, why Rung 5's error mapping depends on Rung 4's schema, and why Rung 10's uncontrolled models trade away some of Rung 6's live cross-field reactivity — you've internalized the ladder, not just memorized ten separate facts.
