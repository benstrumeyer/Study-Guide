# Schema-Driven Validation
> Stop writing `if` statements about your data — write one declarative shape and let it validate, type, and document the form for you.

**Tier:** 4/10 - Schema-Driven Validation | **Lesson handle:** `schema-driven-validation`

## Intuition

You've been through rung 3: you know how to attach a validity rule to a field and, harder, when to surface the error. Do that for field two. Now field three. By field twelve of a real form — signup flows, checkout, onboarding, an internal admin tool — you have twelve almost-identical little functions: `validateEmail`, `validatePassword`, `validateAge`, each hand-rolled, each slightly different in how it phrases "required," each one a place a bug can hide.

Worse: every one of those rules also has to exist on the server, because rung 5 will teach you client validation is UX and server validation is truth. Right now, today, before you've even gotten to the trust boundary, you already have a duplication problem: the same rule ("email must look like an email") is about to be written twice, by two people, at two different times, and drift apart the moment one of them fixes a bug the other doesn't hear about.

The fix is not "write better validation functions." It's a change of medium. Instead of validation logic scattered across `onChange` handlers, `onBlur` handlers, and a submit function, you write one **schema** — a data structure that *describes* the shape and constraints of your form data — and you hand that schema to a validation library and to your form library's **resolver**, which is the adapter that lets the two talk. The schema doesn't just validate. In a typed language it can also *generate the TypeScript type of your form data*, so your fields, your validation, and your types come from one file instead of three that you keep in sync by memory.

This is the same move as moving from imperative `if (x > 0 && x < 100)` sprinkled through a codebase to a single `PositiveIntLessThan100` type. You're not adding a feature. You're picking a better place to put the truth.

## What's actually happening

A validation schema is a declarative description of valid data, built with a library like **Zod**, **Yup**, or **Valibot**. In Zod, for example, you write:

```ts
import { z } from "zod";

const signupSchema = z.object({
  email: z.string().min(1, "Email is required").email("Enter a valid email"),
  password: z.string().min(8, "At least 8 characters"),
  age: z.coerce.number().int().min(13, "You must be at least 13"),
});
```

That single object is now three things at once:

1. **A parser.** `signupSchema.parse(data)` or `signupSchema.safeParse(data)` takes unknown input and either returns validated, typed data or a structured list of issues — field path, message, error code.
2. **A type.** `type SignupForm = z.infer<typeof signupSchema>` derives the TypeScript type directly from the schema. You never write `interface SignupForm { email: string; password: string; age: number }` by hand and hope it matches the validation. There is exactly one place that says what a valid signup looks like, and the type is a *projection* of it, not a second independent claim.
3. **Server-shareable.** Because it's plain code with no framework dependency baked in, the *same file* can be imported on the server and run against the request body before it touches your database. (You'll formalize this as "the trust boundary" in rung 5 — for now, just notice that schema-driven validation is what *makes* sharing across the wire possible. You can't share twelve bespoke `if` functions across a client/server boundary. You can share one schema module.)

The **resolver** is the missing piece that connects this schema to your form library. Form libraries like React Hook Form don't know how to read a Zod schema natively — they know how to call a validation function with the current values and get back an error map in *their* shape. A resolver is that adapter function, usually a small package (`@hookform/resolvers/zod`, `@hookform/resolvers/yup`) someone already wrote for you:

```ts
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";

const form = useForm<SignupForm>({
  resolver: zodResolver(signupSchema),
});
```

Now every `register`, every `handleSubmit`, every re-validate-on-blur decision the form library makes runs your schema under the hood. You stopped writing "when to validate" logic per-field (rung 3 covered that) and you stopped writing "what is valid" logic per-field (this rung). What's left in your component is just markup and wiring — no business rules live in JSX anymore.

```mermaid
flowchart TD
    A[Schema file: shape + rules] -->|z.infer| B[TypeScript type]
    A -->|resolver adapter| C[Form library: React Hook Form]
    A -->|imported as-is| D[Server: validate request body]
    B --> E[Autocomplete + compile errors in your form component]
    C --> F[Field-level errors shown in UI]
    D --> G[422 response if invalid]
```
**One schema fans out into your types, your client validation, and your server validation — instead of three hand-written copies that can drift.**

The deeper mental model: a schema library gives you a small **combinator language** for describing data. `z.string()`, `.min()`, `.email()`, `.optional()`, `.refine()` compose the way `AND`/`OR` compose in boolean logic — you build complex shapes (nested objects, arrays of objects, unions, conditional fields) out of small, testable pieces, instead of one big imperative function that checks everything and is hard to read six months later.

> **Common misconception:** "The schema replaces the form library." It doesn't — it replaces your *validation function*. React Hook Form (or Formik, or whatever holds field state, dirty/touched flags, and re-render subscriptions) is still doing everything from rungs 1–2. The schema only answers "is this data valid, and if not, why" — the resolver is the glue that lets the form library ask that question in its own vocabulary.

## The workflow (copy this)

1. **Write the schema first, before any JSX.** Model the data shape exactly as it will exist in your database/API, not as it happens to be laid out on screen. If the wizard in rung 9 will submit `{ shipping: {...}, billing: {...} }`, the schema is nested that way now, even in a one-page form.
2. **Derive the type. Never hand-write a parallel interface.**
   ```ts
   type SignupForm = z.infer<typeof signupSchema>;
   ```
   If you find yourself writing `interface SignupForm { ... }` next to a schema that describes the same shape, stop — that's the exact duplication this rung exists to kill.
3. **Wire the resolver into your form library's config**, not into individual field handlers.
   ```ts
   useForm<SignupForm>({ resolver: zodResolver(signupSchema), defaultValues });
   ```
4. **Let the form library read errors from `formState.errors`** keyed by field path — that mapping (schema issue path → field error) is exactly what the resolver did for you. You do not write a switch statement translating Zod issues into field errors; that's the resolver's entire job.
5. **Keep field-level messages in the schema, not in JSX.** `.min(1, "Email is required")` — the second argument is the message shown to the user. Resist the urge to override it ad hoc in the component; if a field needs a different message in two different forms, that's two schemas (or a parameterized message), not a JSX-level patch.
6. **Compose, don't copy, for shared shapes.** If `email` is validated identically in a login form and a signup form, extract `const emailField = z.string().email()` and reuse it in both schemas. This is the payoff of a combinator language — shared rules become shared *values*, not shared *comments telling two humans to keep two functions in sync*.
7. **Export the schema from a module with no UI imports**, so it can be imported by a server handler with zero React in the dependency tree. (Rung 5 will make this load-bearing; do it now so it's already true.)

## Produce the artifact

Build a small "profile" form with three fields to see the full loop: schema in, type out, resolver wired, errors rendered.

```ts
// schema/profile.ts — no React import here, on purpose
import { z } from "zod";

export const profileSchema = z.object({
  displayName: z
    .string()
    .min(2, "Name must be at least 2 characters")
    .max(40, "Name must be under 40 characters"),
  email: z.string().min(1, "Email is required").email("That doesn't look like an email"),
  bio: z.string().max(280, "Keep it under 280 characters").optional(),
});

export type ProfileForm = z.infer<typeof profileSchema>;
```

```tsx
// ProfileForm.tsx
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { profileSchema, type ProfileForm } from "./schema/profile";

export function ProfileEditor() {
  const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm<ProfileForm>({
    resolver: zodResolver(profileSchema),
    mode: "onBlur", // rung 3's timing decision, still yours to make
  });

  const onSubmit = (data: ProfileForm) => {
    // `data` is already typed and validated — no re-checking here
    console.log(data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <label htmlFor="displayName">Display name</label>
      <input id="displayName" {...register("displayName")} />
      {errors.displayName && <p role="alert">{errors.displayName.message}</p>}

      <label htmlFor="email">Email</label>
      <input id="email" {...register("email")} />
      {errors.email && <p role="alert">{errors.email.message}</p>}

      <label htmlFor="bio">Bio</label>
      <textarea id="bio" {...register("bio")} />
      {errors.bio && <p role="alert">{errors.bio.message}</p>}

      <button type="submit">Save</button>
    </form>
  );
}
```

Verify it end to end:
- Submit empty: every required field shows its schema message, sourced from `.min(1, "...")`, not from a component-level check.
- Type `"not-an-email"` into email, blur: `errors.email.message` reads `"That doesn't look like an email"` — the exact string from the schema, proving the resolver round-trip works.
- In your editor, hover `data` inside `onSubmit`: it's typed as `{ displayName: string; email: string; bio?: string }` with zero manual typing — that's `z.infer` doing its job.
- Delete the `bio` field from the schema and watch the JSX line referencing `errors.bio` become a TypeScript error (if you're on strict mode) — that's the type-safety payoff: the schema is now the thing your compiler checks your UI against.

## Pitfalls

- **Writing the schema to match the form, not the data.** If your API wants `{ birthDate: Date }` but your form has three separate day/month/year inputs, don't bend the schema into three loose fields "to match the UI." Model the true shape and use `.transform()` (Zod) or field-level composition to bridge UI inputs to schema shape. The schema describes the *data*, not the *widget*.
- **Duplicating a type next to a schema "just to be safe."** The entire point of `z.infer` is that there's one source of truth. A hand-written `interface` sitting next to a schema will silently drift the first time someone edits one and forgets the other — and now you have two rungs 3 & 4 fighting each other.
- **Putting business logic that isn't validation into the schema.** `.refine()` is for cross-field or async rules that are still fundamentally "is this data valid" (password confirmation matches, username not taken). It is not the place for "send a welcome email" or "log this to analytics." Keep the schema pure — no side effects — so it stays safely importable on the server with no surprises.
- **Forgetting the resolver package version has to match the form library and schema library versions.** `@hookform/resolvers` ships per-library adapters (`zodResolver`, `yupResolver`, `valibotResolver`); mixing an old resolver with a new major version of Zod is a real, common source of "errors just don't show up" bugs that look like a form library problem but are a resolver mismatch.
- **Assuming schema validation replaces the need to think about *when* to validate.** This rung sits on top of rung 3, not instead of it. `mode: "onBlur"` vs `"onChange"` vs `"onSubmit"` is still your call — the schema only answers *what's* wrong, not *when* to tell the user.
- **Coercion surprises.** `z.coerce.number()` will happily turn `"abc"` into `NaN` and then fail a `.min()` check with a confusing message, or turn `""` into `0` and pass a `.min(0)` check when you meant "required." Test empty-string and non-numeric input explicitly for every coerced field.

## Terms used

- **Schema** — a declarative description of the shape and constraints of a piece of data, built from library primitives (`z.string()`, `z.object()`, etc.) rather than imperative code.
- **Resolver** — the adapter function that lets a form library (React Hook Form, Formik) call a schema library (Zod, Yup, Valibot) as its validation source and receive errors back in the form library's expected shape.
- **`z.infer` / type inference from schema** — deriving a TypeScript type from a schema definition so the type and the validation logic can never drift apart, because the type *is* a projection of the schema.
- **Combinator** — a small composable building block (`.min()`, `.optional()`, `.refine()`) that combines with others to build up complex validation rules from simple, testable parts.
- **`safeParse` / `parse`** — schema methods that check unknown data against the schema; `parse` throws on failure, `safeParse` returns a `{ success, data | error }` result you can branch on without a try/catch.
- **`.refine()` / `.superRefine()`** — schema-level escape hatches for validation rules that need to see more than one field at once (e.g., password confirmation) or that are not expressible with the base combinators.

## Going deeper

- **Zod, Yup, Valibot are not interchangeable in philosophy**, even though they solve the same problem. Zod is TypeScript-first with inference as a headline feature. Yup predates the current wave and is common in older Formik codebases. Valibot is a newer, more tree-shakeable/bundle-size-conscious alternative with a similar combinator style. Check current docs before committing — API details (especially around `.refine`, async validation, and coercion) change between major versions, and this space moves.
- **Schema composition for reuse across forms**: extracting `const nameField = z.string().min(2)` once and reusing it in `signupSchema`, `profileSchema`, and a server-side `adminCreateUserSchema` is the real payoff at scale — it turns "twelve forms with the same rule" into "one rule imported twelve times," which is what makes rung 5 (trust boundary) and rung 10 (forms at scale) tractable instead of a maintenance nightmare.
- **`.transform()`** lets a schema also normalize data as part of validation (trim whitespace, lowercase an email, coerce a string date into a `Date`) — worth exploring once your basic schema is working, because it collapses another category of "normalize this before I use it" code that used to live in your submit handler.
- Read your chosen library's docs section on **discriminated unions** (`z.discriminatedUnion`) before you hit rung 6's conditional/dependent fields — that's the schema-level tool for "this field only exists/means something different depending on the value of that field," and it's much cleaner than `.refine()` for that specific shape of problem.

## Check yourself

<details>
<summary>Answers</summary>

1. **What are the three things a single schema gives you, and why does having one file produce all three matter more than having three separate hand-written artifacts?**
   A parser (validates data at runtime), a type (via inference, so TypeScript checks your code against the same rules), and a server-shareable module (no UI dependency, importable anywhere). One file means one place to update a rule — with three hand-written artifacts, someone always forgets to update one of the three, and now your type, your client check, and your server check quietly disagree.

2. **What specifically does a "resolver" do, and what does it not do?**
   It adapts a schema library's validate/parse call into the shape a form library expects (an error map keyed by field), so the form library can drive validation off your schema. It does not decide when to validate (that's `mode`, rung 3's job) and it does not hold field state, dirty/touched flags, or re-render behavior — that's still the form library's job.

3. **Why is hand-writing an `interface` next to a Zod schema for the same data a mistake, even if it's "just to be explicit"?**
   It creates a second source of truth for the same shape. `z.infer` derives the type directly from the schema, so they cannot drift. A separately hand-written interface can silently diverge the moment either one is edited without the other — exactly the duplication problem this rung exists to eliminate.

4. **Give an example of when `.refine()` is the right tool, and one thing that should never go inside a schema even though it's tempting to put it there.**
   Right tool: "password" and "confirmPassword" must match — a cross-field rule the base combinators can't express alone. Wrong: any side effect (sending an email, writing an analytics event, calling an API to log something) — schemas should stay pure so they remain safely importable and re-runnable on both client and server with no surprises.

5. **Why does modeling the schema after the true data shape (not the UI layout) matter, using the birth-date example?**
   If the schema mirrors three separate day/month/year inputs instead of a single `Date`, the server and database now have to deal with your UI's accidental structure instead of the real data model. Bridging with `.transform()` or field composition keeps the schema honest about what a "valid record" actually looks like, independent of how any particular form happens to collect it.

</details>

## TL;DR

- Move validation rules out of scattered `onChange`/`onBlur`/submit functions and into one declarative **schema** (Zod, Yup, or Valibot).
- A **resolver** is the adapter that lets your form library (React Hook Form, etc.) run that schema as its validation source and read errors back in its own shape.
- `z.infer<typeof schema>` derives your TypeScript type from the schema — never hand-write a parallel `interface` for the same data.
- The schema module should have zero UI imports, so it's importable unmodified on the server later (rung 5 depends on this).
- Model the schema after the true data shape, not the on-screen widget layout; bridge with `.transform()` if needed.
- Use `.refine()`/`.superRefine()` for cross-field rules; keep schemas pure — no side effects.
- Extract and reuse shared field rules (`emailField`, `nameField`) across multiple schemas instead of copy-pasting constraints.
- Watch coercion (`z.coerce.number()`) — empty strings and non-numeric input can pass or fail in confusing ways; test them explicitly.
- This rung answers *what's valid*; rung 3's timing decisions (`mode: "onBlur"` etc.) still answer *when to show it* — the two compose, neither replaces the other.
