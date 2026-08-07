# Async and Dependent Fields
> Some validations need the network, and some fields need each other — both belong in the model, never in event handlers scattered across the markup.

**Tier:** 6/10 - Async and Dependent Fields | **Lesson handle:** `async-dependent-fields`

## Intuition

Rung 5 drew the trust boundary: client validates for UX, server validates for truth, and a 422 response maps back onto fields. That covers rules the client can check by itself — "is this a valid email shape," "is this field required." But some rules can't be checked by itself at all. "Is this username taken?" "Is this coupon code still valid?" "Does this ZIP code exist?" The only source of truth lives on a server, and every keystroke that might trigger a check is a network round trip.

At the same time, a large form usually isn't a flat bag of independent fields. Country selects the list of valid states. Shipping method depends on cart weight. "Same as billing address" copies one set of values into another. Total price derives from quantity times unit price. These fields don't just have their own state — they have *relationships*. The temptation, especially in a codebase without a clear model, is to wire these relationships together with `onChange` handlers that reach into other fields directly: "when country changes, find the state select DOM node and clear it." That works until you have four or five such relationships stepping on each other, and now nobody can tell you what the form's actual state is without reading every event handler in the file.

Both problems — network-backed checks and inter-field relationships — get solved the same way: pull them out of the DOM and put them in the model. An async validator is just a validation rule that returns a promise instead of a boolean. A dependent field is just a derived value that recomputes when its inputs change. Neither belongs in a click handler; both belong in the same schema/state layer that's already tracking values, dirty, and touched.

## What's actually happening

**Async validation is a race, and you will lose races if you don't manage them.**

Say a signup form checks username availability on blur. The naive version:

```
onBlur: () => {
  checkUsername(value).then(available => setError(available ? null : 'taken'))
}
```

This looks fine until the user types `al`, blurs (fires a check), refocuses, types `alice`, blurs again (fires a second check). If the network is unkind, the response for `al` arrives *after* the response for `alice`. The error state now reflects a stale request, not the user's current input. This is the out-of-order-response problem, and it is not an edge case — it's the default outcome of firing overlapping network calls from typing, which is inherently bursty.

Three techniques fix this, and you need all three, not one:

1. **Debounce** — don't fire a request on every keystroke; wait for a pause (e.g., 300-500ms of no typing) so you're not sending a request per character.
2. **Cancel** — when a new request fires for the same field, cancel the in-flight one (`AbortController` for fetch, cancel tokens for other clients). This stops wasted work and, more importantly, stops a cancelled request's `.then()` from ever running.
3. **Ignore stale** — belt-and-suspenders even with cancellation: tag each request with the value it was validating (or an incrementing sequence number), and when a response comes back, check it against the field's *current* value before applying it. If they don't match, discard the response silently.

Why all three, not just cancellation? Because cancellation depends on network/library cooperation (some environments don't abort cleanly, some proxies buffer the response anyway), and a stale-check is nearly free insurance. Debounce isn't a race-safety measure at all — it's there because uncancelled or not, you don't want to hit your rate limiter by validating on every keystroke.

**Async validation has states beyond valid/invalid — it has a "checking" state.**

A synchronous rule resolves instantly: valid or invalid, done. An async rule has a third phase in between: `idle -> validating -> valid | invalid | error`. The UI needs to represent "validating" (a spinner, a "checking availability…" message) or the user stares at a field with no error and no confirmation, unsure if it's still checking or if the check silently vanished. And async validation can itself fail — the request times out, the server 500s. That's a distinct outcome from "invalid": it means "we don't know," and the UX response should usually be "let them proceed, and let the server re-check on submit" rather than blocking indefinitely on a flaky network call.

**Dependent fields are two different relationships wearing the same name.**

"Dependent field" gets used loosely, but there are two distinct patterns, and conflating them is where bugs come from:

- **Derived fields**: the value is *computed* from other fields and the user never edits it directly. `total = quantity * unitPrice`. The field is effectively read-only from the user's perspective — it's a projection, not independent state. There's no "conflict" to resolve because there's only one source of truth (quantity and unitPrice); total just recomputes.
- **Conditional/reactive fields**: the value is *independently editable*, but something about it — its visibility, its options, its validity — changes when another field changes. Country determines which options populate the state dropdown. State remains user-editable, but its *validity* depends on country, and its *value* may need clearing/resetting when country changes to something that invalidates the old selection.

The bug that shows up constantly: treating a conditional field like a derived field. You clear the state dropdown every time country changes — including when the country didn't actually change value, just re-rendered — and you wipe out a value the user just picked. The fix is to trigger the reset only on an actual value transition of the field being watched, not on every render, and — this is the part people skip — only when the *previous* value would now be invalid. If the user picks Canada, sets state to Ontario, then picks Canada again from a re-rendered options list, Ontario should survive.

```mermaid
flowchart TD
    A[Field changes] --> B{Is this field watched<br/>by another field's rule?}
    B -->|No| Z[Update this field's state only]
    B -->|Yes| C[Recompute dependent field's<br/>options / visibility / validity]
    C --> D{Was dependent field's<br/>current value still valid<br/>under new options?}
    D -->|Yes| E[Leave dependent field's value untouched]
    D -->|No| F[Clear or reset dependent field,<br/>mark it dirty/touched=false]
```
**Take the takeaway: only reset a dependent field when its old value is actually invalidated — never on every parent re-render.**

**Where does the relationship logic live?** Not in the JSX. Not in an `onChange` on the country `<select>` that reaches into a sibling. It lives as a rule attached to the schema/model: "state's allowed values are a function of country" and "state resets when country changes such that the current state is not in the new allowed set." Every mainstream form library expresses this as either a `watch`-style subscription (react-hook-form's `watch`, or a `useEffect` keyed on the watched field) that updates a *piece of shared state*, or as a schema-level `superRefine`/cross-field rule (Zod) that validates the *relationship*, not just each field. The distinction matters: `watch` + effect is for driving *side effects* (populate a new options list, reset a value); a cross-field schema rule is for validating a *constraint* (end date must be after start date) without necessarily mutating anything. Conflating them — trying to "fix" a bad end date by mutating it inside a validator — creates hidden side effects during validation, which is exactly the kind of surprise that makes forms unpredictable. Validators check; effects act. Keep them separate even though they're both triggered by the same field's change.

**Async validation and dependent fields intersect: coupon codes, ZIP-to-city lookups, SKU-to-price fills.** These are dependent fields whose derivation requires a network call. The pattern is the union of both sections above: debounce the trigger, cancel/ignore-stale the request, and while it's in flight treat the dependent field as "pending" rather than either its old or new value. A ZIP code field that triggers a city/state autofill should show the city/state fields as loading, not silently stale, while the lookup resolves — and if the user changes the ZIP again before the first lookup returns, the second lookup's result is the only one allowed to write into city/state.

> **Common misconception:** "I added a debounce, so the race condition is handled." Debounce only reduces *how often* you fire requests — it does nothing about which response you accept once two are in flight. A debounced-but-uncancelled validator still applies whichever response happens to arrive last on the wire, not whichever request was fired last. You need debounce for volume and cancel-or-ignore-stale for correctness; they solve different problems.

## The workflow (copy this)

1. **Classify every field relationship before writing code.** For each field that isn't fully independent, write one sentence: is it *derived* (computed, not directly editable) or *conditional* (independently editable, but validity/options/visibility depend on another field)? This determines whether you need a computed-value function or a watch-and-reset effect.
2. **Put derived fields in the schema/model as computed values, not as separate form state.** If `total` is `quantity * price`, don't give it its own `useState` and an effect to keep it in sync — compute it at render/read time, or as a schema `transform`. There is nothing to desync if there's nothing to keep in sync.
3. **Put conditional fields behind a single watched-value subscription per dependency, not scattered handlers.** One `watch(['country'])` (or equivalent) that: (a) recomputes the allowed option set for the dependent field, and (b) resets the dependent field's value *only if* its current value is no longer in the allowed set.
4. **Express cross-field constraints as schema-level rules, not imperative checks.** `endDate > startDate`, `password === confirmPassword` — these belong in a `superRefine`/`.test()` at the schema level so they run through the same validate-and-report pipeline as every other rule (same error placement, same timing rules from rung 3), attached to whichever field should show the error (usually the second/dependent one).
5. **For every async validator: debounce the trigger, cancel the in-flight request on re-trigger, and stamp/check request identity before applying the result.** Use `AbortController` where the transport supports it; always add the stale-check even if you have cancellation, because cancellation isn't guaranteed to prevent the `.then()` from firing in every environment.
6. **Model three outcomes for async validation, not two.** `pending` (show a spinner/status, don't block navigation away from the field), `valid`/`invalid` (normal error display), and `errored` (the check itself failed — don't treat this as "invalid"; let the field pass client-side and rely on the server's authoritative check at submit, per rung 5's trust boundary).
7. **Never let an async validator block typing.** The input stays fully controlled and responsive regardless of validation state; only the error/pending indicator is gated by the async result.
8. **Re-run all async and cross-field checks on submit**, exactly as rung 3 established for synchronous ones — a debounce that never fired (fast typer, fast submit) or a stale in-flight check must not let an invalid value through.

## Produce the artifact

Build a signup form with three fields — `username`, `country`, `state` — that exercises both mechanisms end to end.

```ts
import { z } from 'zod'

// ---- Async: username availability, debounced + race-safe ----

let latestUsernameRequestId = 0

async function checkUsernameAvailable(username: string, signal: AbortSignal) {
  const res = await fetch(`/api/username-available?u=${encodeURIComponent(username)}`, { signal })
  if (!res.ok) throw new Error('lookup failed')
  const { available } = await res.json()
  return available
}

function useUsernameValidator() {
  const [status, setStatus] = useState<'idle' | 'pending' | 'valid' | 'invalid' | 'errored'>('idle')
  const abortRef = useRef<AbortController | null>(null)
  const debounceRef = useRef<ReturnType<typeof setTimeout>>()

  function validate(username: string) {
    clearTimeout(debounceRef.current)
    abortRef.current?.abort()          // cancel in-flight request
    if (!username) { setStatus('idle'); return }

    const requestId = ++latestUsernameRequestId  // stamp for stale-check
    setStatus('pending')

    debounceRef.current = setTimeout(async () => {
      const controller = new AbortController()
      abortRef.current = controller
      try {
        const available = await checkUsernameAvailable(username, controller.signal)
        if (requestId !== latestUsernameRequestId) return // a newer request won; ignore
        setStatus(available ? 'valid' : 'invalid')
      } catch (err) {
        if (controller.signal.aborted) return             // our own cancellation, not a real failure
        if (requestId !== latestUsernameRequestId) return
        setStatus('errored')                                // unknown, not invalid — server re-checks at submit
      }
    }, 400)
  }

  return { status, validate }
}

// ---- Dependent fields: country -> state options + conditional reset ----

const COUNTRY_STATES: Record<string, string[]> = {
  US: ['CA', 'NY', 'TX'],
  CA: ['ON', 'BC', 'QC'],
}

function useStateOptions(country: string, currentState: string, onReset: () => void) {
  const options = COUNTRY_STATES[country] ?? []
  const prevCountry = useRef(country)

  useEffect(() => {
    if (prevCountry.current === country) return   // no actual transition, don't touch state field
    prevCountry.current = country
    if (currentState && !options.includes(currentState)) {
      onReset()                                    // only reset if old value is now invalid
    }
  }, [country])

  return options
}

// ---- Cross-field schema rule: state must belong to country ----

const signupSchema = z.object({
  username: z.string().min(3),
  country: z.enum(['US', 'CA']),
  state: z.string(),
}).superRefine((data, ctx) => {
  const allowed = COUNTRY_STATES[data.country] ?? []
  if (!allowed.includes(data.state)) {
    ctx.addIssue({
      code: z.ZodIssueCode.custom,
      path: ['state'],                              // error attaches to the dependent field
      message: `Select a state valid for ${data.country}`,
    })
  }
})
```

Notes on what each piece is doing and why it's shaped this way:

- `useUsernameValidator` debounces (400ms `setTimeout`), cancels (`AbortController`), and stale-checks (`requestId !== latestUsernameRequestId`) — all three, per the workflow. It also treats an aborted request as a non-event rather than an error, and a genuine network failure as `errored`, distinct from `invalid`.
- `useStateOptions` only calls `onReset` when country *actually changed* (`prevCountry.current === country` guard) and only when the *current* state value is no longer valid — a re-render with the same country never wipes a user's selection.
- The Zod `superRefine` is the authoritative cross-field constraint, and it's the same schema you'd send to the server per rung 5 — the "state must belong to country" rule doesn't live twice in two languages, it lives once and validates both client and server.

## Pitfalls

- **Firing an async check on every keystroke.** Without debounce you spam the endpoint and usually hit a rate limit before the user finishes typing. Debounce is not optional polish; it's required for the feature to work under real usage.
- **Trusting cancellation alone.** `AbortController` doesn't guarantee the `.then()`/`.catch()` never runs in every runtime/library combination, and some in-flight requests (e.g., through certain caching layers) can't truly be cancelled. Always pair it with a stale-response check.
- **No "pending" UI state.** If async validation only has valid/invalid, users either submit mid-check (race with the server) or stare at an ambiguous blank field wondering if anything is happening.
- **Treating a failed lookup as "invalid."** A timeout or 500 means "unknown," not "wrong." Blocking submission on an infrastructure hiccup is a worse UX than letting it through and having the server's authoritative check (rung 5) catch it on submit.
- **Resetting a dependent field on every parent re-render instead of on an actual value transition.** This silently deletes user input whenever the parent component re-renders for unrelated reasons (e.g., a sibling field's validation running).
- **Confusing derived and conditional fields.** Giving a purely computed value (`total`) its own independent state and an effect to "keep it synced" introduces a desync window that shouldn't exist — just compute it.
- **Doing side-effecting resets inside a validator.** A cross-field validator (`superRefine`, `.test()`) should report whether the state is valid; it should not reach out and mutate another field's value as a "fix." Validation and effects are different lifecycles — mixing them makes both unpredictable and hard to test in isolation.
- **Forgetting to re-run cross-field and async checks at submit.** A fast typer can submit before a debounce timer fires; a stale in-flight async check can still be "pending" when submit is clicked. Submission must force a final synchronous pass over sync rules and either await or re-trigger async ones (see rung 9 for the full submission lifecycle).
- **Watching too much.** Subscribing to the entire form's values to compute one dependent field re-runs the derivation on every keystroke in the form, not just the field it actually depends on. Scope the subscription to the specific field(s) the dependency needs (rung 10 covers this as a performance concern at scale).

## Terms used

- **Debounce** — delaying an action until a pause in triggering events, so rapid repeated events (keystrokes) collapse into one effective trigger.
- **Cancel / abort** — actively terminating an in-flight async request so its result is discarded, typically via `AbortController.abort()`.
- **Stale response** — a response to a request that is no longer the most recent one for that field; must be identified and ignored even if not cancelled.
- **Race condition** — a bug caused by the relative timing/order of concurrent operations, here: overlapping validation requests resolving out of order.
- **Derived field** — a field whose value is computed from other fields, with no independent editable state of its own.
- **Conditional (reactive) field** — a field that remains independently editable but whose valid options, visibility, or validity depend on another field's value.
- **Cross-field validation** — a rule that spans two or more fields' relationship (e.g., end date after start date), rather than validating one field in isolation.
- **`superRefine` / custom refinement** — a Zod (or equivalent library) mechanism for attaching validation logic that isn't expressible as a single-field type/shape check, often used for cross-field rules.
- **Watch / subscribe** — reading a specific field's live value to drive a side effect (e.g., react-hook-form's `watch`) without subscribing the whole form.
- **Pending state** — the "in progress" phase of an async validation, distinct from both valid and invalid.

## Going deeper

- Read your form library's docs on watched/dependent fields (e.g., react-hook-form's `watch` and `useWatch`, or the equivalent subscription primitive in whichever library you're using) — the exact scoping API differs, but the debounce/cancel/stale-check discipline above applies regardless of library.
- Read up on `AbortController` and `AbortSignal` (MDN) if you haven't used them for fetch cancellation before — it's the standard mechanism and worth understanding beyond copy-pasting.
- Look at how your schema library expresses cross-field/async refinements (Zod's `superRefine` and `.refine` with an async predicate, Yup's `.test`) — async schema-level validation exists and can replace some hand-rolled hooks, at the cost of coordinating debounce/cancel yourself around the schema call.
- Rung 5 (Trust Boundary) is the direct prerequisite here — async client validation is still just UX; the server remains the authority, especially for anything checking uniqueness or availability, where a race between two users makes even a perfect client-side check non-authoritative.
- Rung 9 (Wizards, Files, and the Submission Lifecycle) covers what happens when a submit is attempted while an async validator is still pending — worth reading next if this lesson raised that question.

## Check yourself

1. Why isn't debounce alone sufficient to prevent an async validator from showing a stale result?
2. What's the concrete difference between a derived field and a conditional field, and why does that difference change how you write the code for each?
3. A cross-field validator finds that `endDate` is before `startDate`. Should the validator itself change `endDate` to fix it? Why or why not?
4. An async username check times out. Should the field be marked invalid? What should happen instead?
5. Why should a `watch`/dependency subscription be scoped to the specific field(s) it depends on, rather than the whole form?

<details><summary>Answers</summary>

1. Debounce only controls *how often* requests fire; it doesn't control the *order in which responses arrive*. Two debounced requests can still resolve out of order over the network, so you additionally need cancellation and/or a stale-response check (matching the response to the request that's still current) to guarantee the applied result matches the field's current value.
2. A derived field's value is fully computed from other fields — it has no independent state and should be computed at read time (or via a schema transform), not stored and synced. A conditional field is independently editable by the user, but its valid options/visibility/validity depend on another field — it needs a watch-and-conditionally-reset pattern, not a straight recompute, because you must preserve the user's own choice whenever it's still valid.
3. No — validators should report validity, not mutate other fields. Fixing `endDate` inside the validator turns validation into a hidden side effect, which makes the form's behavior unpredictable and hard to test; if an automatic correction is genuinely desired, it should be a separate, explicit effect triggered off the field's own change, not folded into the validation pass.
4. No — invalid means "known to violate a rule"; a timeout means "unknown." The field should show an `errored`/unknown state (or simply not block on it), and the authoritative check should happen again at submit via the server, consistent with the trust-boundary rule that only the server's response is final truth.
5. Scoping the subscription to just the depended-on field(s) means the dependent computation only re-runs when something relevant actually changes. Subscribing to the whole form re-runs the derivation on every keystroke anywhere in the form, which is wasted work that gets expensive as the form grows (this becomes a real performance problem at the scale rung 10 addresses).

</details>

## TL;DR

- Async validation is a race: **debounce** (limit request volume), **cancel** in-flight requests on re-trigger, and **ignore stale responses** by checking request identity before applying results — all three, not just one.
- Async validators have three outcomes, not two: `pending` (show it), `valid`/`invalid` (normal), and `errored` (unknown — don't treat as invalid; let the server's submit-time check be authoritative).
- Derived fields (computed, not user-edited) should just be computed, not stored-and-synced; conditional fields (user-edited, but constrained by another field) need a watch-and-conditionally-reset pattern that only clears a value when it's actually no longer valid.
- Only reset a dependent field on a real value transition of the field it depends on, and only when the current value is invalidated by the new state — never on every re-render.
- Cross-field constraints belong in the schema (e.g., Zod `superRefine`) as validation, not as imperative mutation inside an event handler — validators check, effects act, keep them separate.
- Relationship logic (both async and dependent-field) lives in the model/schema layer, never as ad hoc handlers reaching into sibling fields in the markup.
- Re-run every async and cross-field check at submit — a fast submit can beat a debounce timer, and a stale pending check must not let bad data through.
- Async validation must never block typing — the input stays responsive; only the status/error indicator is gated.
