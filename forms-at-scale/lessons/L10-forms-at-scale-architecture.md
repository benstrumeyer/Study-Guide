# Forms at Scale
> A 40-field form stays fast by letting fields own their re-renders, and stays correct by composing nine separately-learned pieces into one architecture.

**Tier:** 10/10 - Forms at Scale | **Lesson handle:** `forms-at-scale-architecture`

## Intuition

Every rung before this one taught you a piece in isolation: track dirty and touched, validate on the right timing, lift rules into a schema, mirror that schema on the server, debounce async checks, wire up ARIA, autosave without losing work, split the thing into a wizard. Each piece was correct on its own, tested on a form with five or eight fields.

Now put 40 fields on the screen at once. The pieces you built don't break individually — they break together, in a new way that only shows up at scale: **rendering**. A naive form built the way you'd build a 5-field form — one `useState` object holding all values, one component subscribing to all of it — re-renders every field on every keystroke. At 5 fields that's invisible. At 40, with derived fields, cross-field validation, and conditional visibility all recalculating on each render, it's a form that visibly lags a beat behind the user's typing. Users notice lag in text inputs faster than almost anything else in a UI — it reads as "broken," not "slow."

The fix is not a new concept — it's an architectural inversion of one you already know. Rung 1 taught you that a controlled input's value is a projection of state. This lesson teaches you when to *stop* doing that — to let a field own its own DOM node and value between renders, and only synchronize with the shared model at meaningful moments (blur, submit, validation). This is "uncontrolled, but not dumb": you get the escape from full-model-controlled re-renders without giving up validation, schema-derivation, or draft persistence.

The second half of this lesson isn't a new technique at all — it's the diagram. You now hold nine pieces. The job of "Forms at Scale" is to show you the one picture where schema, validation, trust boundary, async/dependent fields, accessibility, persistence, and submission all sit in their correct relationship to each other and to the render layer, so you can defend the shape of a real form architecture in a design review, not just each piece separately.

## What's actually happening

### The rendering problem, precisely

A form with a single state object and top-level `useState`/`useReducer` looks like this:

```
FormRoot (owns { field1, field2, ..., field40 })
  ├── Field1 (reads formState.field1)
  ├── Field2 (reads formState.field2)
  ├── ...
  └── Field40 (reads formState.field40)
```

Every `setFormState` call — meaning every keystroke in *any* field — replaces the object, and React re-renders `FormRoot` and, by default, every child that reads from `formState`, because they're all subscribed to the same state via the same parent re-render. You can memoize each `FieldN`, but memoization only helps if the props passed to it are referentially stable, and `formState.field7` is a fresh primitive/object on every keystroke of `formState.field3` unless you've done real work to prevent that.

Two independent costs compound here:

1. **Re-render cost**: 40 components re-rendering on every keystroke, even memoized ones, because React still has to run the reconciliation check on each.
2. **Recompute cost**: if validation, derived fields, or conditional visibility ("show field 12 only if field 7 = X") are computed inline during render from the full form state, they *all* re-run on every keystroke too — even for fields nowhere near what changed.

At 5 fields this is noise. At 40, with a couple of expensive derived calculations (say, a schema `.refine()` that touches 10 fields, or a running total), it is the difference between a form that feels instant and one that feels like typing through mud.

### The fix: field-level subscriptions

The pattern — used by libraries like React Hook Form, and independently arrived at by any team that has hit this wall — is to stop storing field values in React state that the form-level component re-renders on. Instead:

- Each field is **uncontrolled** at the DOM level: the input owns its own value via the browser's native input state (a ref reads it when needed), not via `value={state.field}` + `onChange`.
- A **subscription store** (not React state) holds the live values, dirty/touched flags, and errors — outside the React render tree, updated synchronously on every change.
- Each field component **subscribes only to its own slice** of that store (and whatever it's derived from) using a selector, so a change to field 3 only re-renders the component(s) that actually read field 3.
- The **form-level component never re-renders on a keystroke** — it renders once, holds refs to the fields, and only re-renders on structural changes (a field being added/removed, a step change in a wizard).

This is why React Hook Form's central metaphor is "uncontrolled inputs, uncontrolled by default, opt into being watched." The rung-1 controlled input is not wrong — it's the correct default for interactive, always-in-sync UI. At 40 fields, most fields don't need every other field to know their value on every keystroke; they need it at blur, at submit, and where explicitly declared as a dependency (cross-field validation, derived fields — rung 6). The architecture should reflect that: subscribe narrowly, not broadly.

> **Common misconception:** "Uncontrolled" means "unvalidated" or "we lose the single source of truth." It doesn't. The DOM node is the source of truth for the *live keystroke value*; the store is the source of truth for the *committed, validated, persisted* value. You still validate, still derive types from a schema, still autosave — you've just decoupled "what re-renders on every keystroke" from "what the model contains." The model updates on every keystroke too (the store does), it's *React's render cycle* that's decoupled from it.

### Selector-based subscriptions in practice

The mechanism under the hood is a plain pub/sub store plus a hook that subscribes to a computed slice:

```mermaid
flowchart TD
    A["Keystroke in Field 7"] --> B["DOM input updates itself (uncontrolled)"]
    B --> C["onChange fires: store.setValue('field7', v)"]
    C --> D["Store notifies subscribers of 'field7' and its dependents"]
    D --> E{"Who subscribed to field7?"}
    E -->|"Field7's own error/dirty display"| F["Re-render Field7 only"]
    E -->|"Derived field 'total' watches field7"| G["Re-render Total display only"]
    E -->|"Fields 1-6, 8-40"| H["No re-render — not subscribed"]
```
**A keystroke updates the store synchronously, but only the components that declared a dependency on that field re-render — everything else is untouched.**

This is the same idea as a fine-grained reactive store (Zustand, Jotai, Valtio) applied specifically to form state, and it's exactly what React Hook Form, Formik's `FastField`, and TanStack Form all converge on independently — because it's the only way to reconcile "one schema-validated model" (rung 4) with "cheap re-renders at scale." If you ever build a form library primitive from scratch, this selector-subscription is the one piece of genuinely new mechanism in the whole ladder; everything else is composition of what you already know.

### Composition: where the other nine rungs plug in

The second job of this lesson is the map. A 40-field production form is not "the rendering trick plus nothing" — it's every prior rung, wired into the render-layer architecture at a specific point:

```mermaid
graph TD
    Schema["Schema (Rung 4)<br/>single Zod/Yup source"] --> Resolver["Resolver<br/>schema -> validation + types"]
    Resolver --> Store["Field-level store (Rung 10)<br/>uncontrolled inputs, selector subscriptions"]
    Store --> Validation["Validation timing (Rung 3)<br/>late-then-eager per field"]
    Store --> Async["Async/dependent fields (Rung 6)<br/>debounce, cancel, cross-field"]
    Store --> Persist["Autosave/draft (Rung 8)<br/>debounced writes, dirty-gated"]
    Store --> A11y["Accessible errors (Rung 7)<br/>aria-invalid, live region, focus mgmt"]
    Schema --> Server["Trust boundary (Rung 5)<br/>shared schema, 422 -> field errors"]
    Store --> Wizard["Wizard/steps (Rung 9)<br/>one model, per-step validation"]
    Wizard --> Submit["Submission lifecycle (Rung 9)<br/>idempotent, double-submit-proof"]
    Server --> Submit
```
**Every earlier rung is a subsystem hanging off the same field-level store — scale doesn't replace them, it's the wiring diagram that makes them coexist without killing performance.**

Read this diagram as the answer to "how do I defend this architecture in a review": point at the store as the single place state lives, and name each spoke as a rung you've already built correctly in isolation. The only genuinely new box is the store itself and its selector subscriptions — everything else is a rung you already know, attached at its natural point.

### Where the tradeoffs actually bite

Field-level subscription isn't free, and it isn't always the right call. A markdown table earns its place here because this is a real tradeoff matrix, not a "better" and a "worse" option:

| Concern | Controlled (rung 1 default) | Field-level uncontrolled (this rung) |
|---|---|---|
| Fields where every keystroke must be visible elsewhere (live preview, char counter tied to a sibling) | Natural fit — value is already in shared state | Needs an explicit subscription/watch; more setup |
| Re-render cost at 5-10 fields | Negligible | Solving a problem you don't have yet |
| Re-render cost at 30-40+ fields with derived/cross-field logic | Visible input lag | Flat — only dependents re-render |
| Programmatic field control (set value from outside, reset, prefill from API) | Trivial — it's just `setState` | Needs the store's imperative API (`setValue`, `reset`) — same idea, different call site |
| Debuggability ("what does the form currently hold") | One `console.log(state)` | Must go through the store's `getValues()`; DOM and store can transiently disagree between keystroke and store update (usually microseconds, but real) |
| Testing | Standard React Testing Library patterns | Same, but you assert on the store/DOM value, not on props passed down |

The honest takeaway: don't reach for field-level subscription because 40 fields sounds impressive. Reach for it when you've profiled (or can reasonably predict) that full-model re-renders will cause visible lag — typically once you have both a real field count *and* nontrivial per-render computation (schema validation of a big object, derived totals, conditional visibility trees). A 15-field form with cheap validation is often fine fully controlled. A 12-field form with an expensive `.refine()` running synchronously on every keystroke can lag *before* you reach 40 fields at all — the field count is a proxy, not the actual cause.

## The workflow (copy this)

1. **Confirm you actually have the problem.** Before restructuring, check: does typing in one field visibly lag, or does DevTools' React Profiler show unrelated fields re-rendering on a keystroke? If not, stay controlled — this rung is a scaling response, not a default.
2. **Pick a field-level form library rather than hand-rolling the store.** (React Hook Form, TanStack Form, or equivalent for your framework.) The selector-subscription mechanism is fiddly to get right — stale closures, batching, effect-timing bugs — and is exactly the kind of infrastructure you don't want to own.
3. **Keep the schema as the single source of truth (rung 4).** Wire it in via the library's resolver so validation rules and TypeScript types still derive from one place — field-level rendering changes *how* state updates propagate, not *where* validation rules live.
4. **Register each field as uncontrolled by default.** Let the library bind the ref; only opt a field into "watched" (React-state-synced) mode when something else genuinely needs to react to its every keystroke (a live total, a character counter, a sibling's conditional visibility).
5. **Re-attach dependent-field logic (rung 6) as explicit `watch`/subscribe declarations**, not as a blanket "recompute everything on every change." Each derived value should name exactly the fields it depends on.
6. **Re-attach validation timing (rung 3) per field.** Late-then-eager still applies per field — it doesn't need to know about the other 39.
7. **Re-attach autosave (rung 8) off the store's change events, debounced, gated on real dirty state** — not off a React effect keyed to the whole form object (which would defeat the point of decoupling renders).
8. **Re-attach accessibility (rung 7) per field** — each field still owns its own `aria-invalid`/`aria-describedby`/error text; a live region at the form level still announces submit-time error counts.
9. **Re-attach the trust boundary (rung 5) and submission lifecycle (rung 9) unchanged** — they operate at submit time on the assembled values, which the store's `getValues()`/`handleSubmit` gives you as a plain object regardless of how individual fields rendered.
10. **Profile again.** Confirm the re-render count dropped for unrelated fields and that submit-time validation, autosave, and accessibility behavior are unchanged from before the refactor.

## Produce the artifact

Build (or refactor) a **40-field form's field architecture** — not a mockup, the actual state/subscription wiring — and produce two things:

**1. A before/after render-count proof.** Using your framework's profiler (React DevTools Profiler, or a manual render counter), record: typing one character in a middle field, how many field components re-render (a) in your current/naive implementation and (b) after moving to field-level subscriptions. You should be able to state something like "before: all 40 fields re-render on every keystroke; after: 1 field (plus any explicit watchers) re-renders." Don't fabricate numbers — actually run it and report what you observe.

**2. A one-page architecture note** (this can be a README section or a design doc) with:
   - The composition diagram (adapt the one above to your real form) showing where each rung's concern attaches to the store.
   - A short "what's controlled vs uncontrolled and why" list — name the 2-4 fields (if any) that are intentionally watched/controlled because something else depends on their live value, and why every other field is left uncontrolled.
   - The one sentence you'd say in a design review if asked "why isn't this just one big `useState`": something like *"At this field count with cross-field validation, a shared state object re-renders every field on every keystroke; field-level subscriptions keep the schema and validation as the single source of truth while only re-rendering what actually depends on the changed value."*

If you don't have a real 40-field form handy, build a representative slice: 12-15 real fields plus 2-3 genuinely derived/cross-field ones (enough for the recompute cost to show up), and note in your artifact that it's a representative slice, not the full form.

## Pitfalls

- **Reaching for field-level subscriptions on a small form "for scalability."** This is premature architecture for a problem you can't yet feel. It adds real complexity (imperative APIs, watch declarations, subtler debugging) that a 6-field settings form doesn't need. Default controlled; upgrade when profiling says to.
- **Watching everything "just in case."** If half your 40 fields are `watch()`-ed at the top level, you've recreated the full-re-render problem with extra steps and a library dependency. Watch only what has a real consumer.
- **Letting derived/cross-field computations recompute from the *entire* form state instead of their declared dependencies.** This silently reintroduces the recompute cost even after you've fixed the re-render cost — profile the computation, not just the render count.
- **Forgetting that uncontrolled fields still need controlled moments.** Programmatic resets (loading a draft — rung 8, prefilling from an API, wizard step navigation — rung 9) must go through the store's imperative `setValue`/`reset`, not by trying to mutate the DOM node directly. Skipping this is how "draft recovery" quietly breaks when you migrate to field-level subscriptions.
- **Treating the store as a replacement for the schema.** The store holds live values and subscription wiring; the schema (rung 4) still owns what's valid and what type things are. Don't let ad hoc field-level checks creep back in once you have a store — that's the same drift rung 4 warned you about, just at the store layer instead of the component layer.
- **Skipping the accessibility re-check after refactoring.** Moving to uncontrolled fields can accidentally break `aria-describedby` wiring if error state and DOM ids drift out of sync during the migration — verify with a screen reader or automated a11y check after, not just visually.
- **Assuming server-side validation (rung 5) needs to change for this.** It doesn't — the trust boundary operates on the assembled submission payload, which is identical in shape whether the client rendered those fields controlled or uncontrolled. Don't let a client-side rendering refactor bleed into server contract changes.

## Terms used

- **Controlled input** — a field whose DOM value is fully driven by React state on every render (rung 1).
- **Uncontrolled input** — a field whose DOM value is owned by the browser between renders; React reads it via ref rather than driving it.
- **Field-level subscription** — a pattern where each field (or derived value) subscribes only to the store slice it depends on, so unrelated field changes don't trigger its re-render.
- **Selector** — the function that picks which slice of shared state a component subscribes to; narrows re-renders to exactly what changed.
- **Store (form store)** — the external, non-React-state object holding live field values, dirty/touched/error metadata, updated synchronously on change and read imperatively via `getValues()`/`setValue()`.
- **Watch** — opting a specific field into React-state-synced (effectively controlled) behavior because another part of the UI needs its live value.
- **Reconciliation cost** — the work React does checking whether a component needs to re-render, independent of whether the DOM actually changes; this cost is paid even for memoized components unless the parent doesn't re-render them in the first place.
- **Derived field** — a value computed from one or more other fields (rung 6), which must declare its dependencies explicitly to avoid recomputing on unrelated changes.

## Going deeper

- Compare how React Hook Form (`register`/`watch`/`useController`), TanStack Form, and Formik's `FastField` each implement the same selector-subscription idea, to see the pattern is a shape, not a specific library's trick.
- Look at how virtualization (windowing) interacts with a 40+ field form if fields are grouped into scrollable sections — off-screen fields can be unmounted, which changes what "dirty" and "touched" mean if a user scrolls past a field without focusing it. This is a genuine edge case worth designing for deliberately, not stumbling into.
- Read your chosen form library's docs on how it handles array/repeating fields (`useFieldArray`-style) at scale — a 40-field form with a repeating section (e.g., "add another dependent") stresses the subscription model differently than 40 flat fields.
- Revisit rung 9's submission lifecycle and confirm idempotency/double-submit protection is unaffected by this rung's changes — it should be, since submission operates on the assembled model, not on individual field render strategy.

## Check yourself

<details>
<summary>Q1: Why does a single `useState` object holding all 40 field values cause every field to re-render on every keystroke, even if each field component is wrapped in `React.memo`?</summary>

<details>
<summary>Answer</summary>

Because the parent form component re-renders on every `setState` call (since the state object changed), and unless each field's *props* are referentially stable across that re-render, `memo` doesn't help — a new object/primitive is typically passed down each time. The deeper issue is architectural: all fields are subscribed to the same top-level state, so any change to that state is a change every subscriber sees, memo or not, because memo only skips re-render for *identical* props, and the whole point of controlled state is that the value prop for the changed field is different — and often other props tied to the same object reference change too.
</details>
</details>

<details>
<summary>Q2: Does moving to uncontrolled, field-level-subscribed inputs mean you give up schema-driven validation (rung 4) or the client/server trust boundary (rung 5)? Why or why not?</summary>

<details>
<summary>Answer</summary>

No. The schema still governs what's valid and still derives types; it's wired in via a resolver regardless of whether fields are controlled or uncontrolled. The trust boundary operates on the assembled submission payload at submit time, which looks identical either way. What changes is only *how live keystroke values propagate to React's render tree* — not what's considered valid, not what's sent to the server.
</details>
</details>

<details>
<summary>Q3: You have a 40-field form where field 12's error message must change based on field 7's value (cross-field validation). How should this dependency be declared in a field-level-subscription architecture, and what goes wrong if you don't declare it explicitly?</summary>

<details>
<summary>Answer</summary>

It should be declared as an explicit watch/subscription: field 12's validation function names field 7 as a dependency, so field 12 only recomputes when field 7 (specifically) changes. If you instead recompute all cross-field validations from the full form state on every change, you reintroduce the recompute cost (and often the re-render cost) that field-level subscriptions were meant to eliminate — the render count improves but the CPU work per keystroke doesn't.
</details>
</details>

<details>
<summary>Q4: A teammate proposes converting a 6-field login form to field-level uncontrolled subscriptions "for consistency with the big form." What's the right response?</summary>

<details>
<summary>Answer</summary>

Push back with the tradeoff table: at 6 fields with cheap validation, full-model controlled state has negligible re-render cost and is simpler to reason about, debug, and test. Field-level subscription adds real complexity (imperative APIs, watch declarations) that only pays for itself once render/recompute cost is actually visible or predictable. Consistency across a codebase is a fine tie-breaker, but it shouldn't override "don't solve a problem you don't have."
</details>
</details>

<details>
<summary>Q5: In the composition diagram, autosave (rung 8) hangs off the store rather than off a top-level React effect watching the whole form object. Why does that placement matter?</summary>

<details>
<summary>Answer</summary>

Because a top-level effect watching the whole form object would need to re-run (or at least re-check) on every field's change, which reintroduces a form-wide subscription — the exact thing field-level architecture is trying to avoid. Hanging autosave off the store's own change events (debounced, gated on dirty state) lets it react to relevant changes without requiring React to re-render the form root on every keystroke.
</details>
</details>

## TL;DR

- A single `useState` object for 40 fields causes every field to re-render on every keystroke — invisible at 5 fields, visible lag at 40 with real validation/derivation cost.
- The fix is field-level subscription: uncontrolled inputs at the DOM level, a store outside React's render cycle, and selectors so only dependent components re-render on a given field's change.
- This is not a rung-1 contradiction — it's knowing when to stop defaulting to controlled and start subscribing narrowly.
- Watch/opt-in only the handful of fields that genuinely need their live value read elsewhere (totals, counters, conditional visibility); leave everything else uncontrolled.
- Every other rung (schema, trust boundary, async/dependent fields, accessibility, autosave, wizard/submission) still applies unchanged — this rung is the wiring diagram, not a replacement for any of them.
- Derived/cross-field logic must declare its dependencies explicitly, or you reintroduce recompute cost even after fixing render cost.
- Don't adopt this pattern preemptively — profile first; a small form with cheap validation is fine fully controlled.
- Submission (rung 9) and the trust boundary (rung 5) operate on the assembled payload and are unaffected by how individual fields render.
- Programmatic resets (draft recovery, wizard navigation, prefill) must go through the store's imperative API, not by touching the DOM directly.
- The artifact for this rung is proof (a render-count before/after) plus a one-paragraph architectural defense you can say out loud in a review.
