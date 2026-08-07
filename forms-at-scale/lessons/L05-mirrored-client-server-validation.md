# The Trust Boundary
> Client validation is UX, server validation is truth — share the schema across the wire and map structured 422 errors back onto fields.

**Tier:** 5/10 - The Trust Boundary | **Lesson handle:** `mirrored-client-server-validation`

## Intuition

You've built a schema-driven form. Zod runs on every keystroke, the resolver hands React Hook Form or Formik a tidy error map, and the submit button stays disabled until everything is green. It feels done. It isn't.

Every rule you wrote in that schema is a *request*, not a guarantee. The browser running your JavaScript belongs to the user, not to you. They can open devtools and call your submit handler directly with `{ age: -5 }`. They can turn off JavaScript. They can replay a captured request with curl, a year after you shipped, against a schema version that no longer matches what the client sends. None of that is a hypothetical attacker in a hoodie — it's just Tuesday for any API that faces the internet.

So the client-side validation you spent lesson 4 building is a courtesy. It exists to give the user fast, friendly feedback before a round trip. It does not exist to protect your database, your business rules, or your other users. That job belongs entirely to the server, which is the only party that can't be tampered with by the person submitting the form.

This lesson is about the seam between those two worlds: how to avoid writing your validation logic twice, and how to take the server's inevitable rejection — a 422 with a pile of field errors — and put it back exactly where the client-side errors would have gone, so the user never has to know which side of the wire caught the problem.

## What's actually happening

Two claims sit at the center of this lesson, and they're in tension with each other:

1. **Never trust the client.** Every request the server receives could be malicious, malformed, or simply out of date with the schema. The server must independently validate every field, every time, with no exceptions for "the frontend already checked this."
2. **Don't write the rules twice.** Duplicated validation logic drifts. The client schema says `password` needs 8 characters; six months later someone bumps the server rule to 12 and forgets the client. Now users pass client validation, submit, and get a confusing server error for a rule they were never shown.

The resolution is schema sharing, not trust delegation. You still validate independently on both sides — but both sides run the *same* schema definition, so there's exactly one place the rule lives. In a full-stack TypeScript app (Next.js, tRPC, a monorepo with a shared package) this is close to free: put the Zod schema in a package both the client and the API route import. In a split-stack app (React frontend, separate Rails/Django/Go API) you can't literally share a JS object across languages, but you can still share the *specification* — generate both sides from one JSON Schema / OpenAPI document, or treat one side as the source of truth and keep the other in lockstep with a contract test that fails CI when they diverge.

The part people get wrong is thinking schema sharing is the whole lesson. It's necessary but not sufficient, because even with a perfectly shared schema, the server will still reject requests the client waved through — an email that's syntactically valid but already taken, a coupon code that expired between page load and submit, a file that fails a virus scan. These are validations that *cannot* run on the client at all, because they require data or logic the client doesn't have (lesson 6 covers the async/dependent version of this in depth; here we care about the transport).

So the real shape of this lesson is: share what can be shared, then build a reliable pipe for the errors that can only be discovered server-side to travel back and land on the right field.

```mermaid
sequenceDiagram
    participant U as User
    participant C as Client (schema v1)
    participant S as Server (schema v1, source of truth)
    participant D as Database

    U->>C: Fill form, click submit
    C->>C: Validate against shared schema
    Note over C: Fails fast, no request sent
    U->>C: Fix errors, resubmit
    C->>S: POST /api/users (validated payload)
    S->>S: Re-validate against same schema
    S->>D: Check uniqueness, business rules
    D-->>S: Email already taken
    S-->>C: 422 { errors: [{ path: "email", message: "..." }] }
    C->>C: Map server errors onto form state
    U->>C: Sees error under Email field, same as client-side would show
```
**Caption: the client validates first for speed, but the server validates again — and always has the last word.**

### Why the client can't be trusted, concretely

It's worth being specific about *why*, not just asserting it, because "never trust the client" can sound like paranoia until you see the mechanism:

- **The request never has to go through your form.** `fetch('/api/signup', { method: 'POST', body: JSON.stringify({...}) })` in the browser console bypasses every onChange handler, every Zod `.parse()`, every disabled-submit-button check you wrote. Your client validation code simply isn't in the request path when someone calls the endpoint directly.
- **JavaScript can be disabled or fail to load.** A CDN hiccup, a corporate proxy that strips scripts, a bot — the HTML form still POSTs.
- **Old clients keep talking to new servers.** A mobile app pinned to a cached bundle, a browser tab left open for three days, a stale service worker — all can submit against a schema version the server has since tightened.
- **The schema itself can be edited client-side.** If your "shared" schema is just JS shipped to the browser, an attacker can load it, see exactly what your validation rules are, and craft input that satisfies the pattern in the code while violating the intent (e.g., a regex that accidentally allows extra whitespace that breaks a downstream `LIKE` query).

None of this makes client validation pointless — it massively improves the experience for the 99.9% of honest, JS-enabled users. It just means the server's job is not "trust but verify." It's "verify, full stop," and the client's job is purely to make verification fast and pleasant for people who aren't trying to break anything.

> **Common misconception:** "We validate on the client with Zod, so the server just needs to check auth and save the row." This is the single most common way forms-at-scale apps get corrupted data, because the moment *anyone* bypasses the client — an old app version, a script, an internal tool hitting the API directly — there's nothing left standing between arbitrary input and your database.

### The shape of a 422

REST doesn't have one canonical validation-error format, but a workable convention converges across most APIs (this is close to what's sometimes called a "problem details" style, RFC 7807-influenced, though you don't need to adopt that spec wholesale — just be consistent):

```json
{
  "errors": [
    { "path": "email", "message": "This email is already registered" },
    { "path": "billingAddress.zip", "message": "Not a valid postal code for this country" }
  ]
}
```

Three things matter about this shape:

- **`path` uses the same dot/bracket notation your form library uses for nested fields.** React Hook Form's `setError` and Formik's `setFieldError` both key off a string path like `billingAddress.zip` or `items.2.quantity`. If the server's `path` values don't match the client's field names character-for-character, the mapping step silently fails and errors disappear instead of landing on a field — this is the single most common bug in this lesson's territory, and it's invisible until QA fills out a form wrong on purpose.
- **`message` is meant for the end user**, not a stack trace or an internal error code. If the server can only produce an internal code (`E_DUPLICATE_KEY`), translate it to human copy at the API boundary, not in the component that renders the error.
- **Status code is 422 Unprocessable Entity, not 400 Bad Request**, by convention in most modern APIs — 400 says "I couldn't even parse this," 422 says "I parsed it fine, but the *values* are invalid." Your client-side error handling should branch on this: 422 means "map these to fields," 401/403 mean "auth problem, don't touch the form," 500 means "something broke, show a generic retry banner," and a network failure means "we don't know what happened, don't clear the user's typed data."

```mermaid
flowchart TD
    A[Submit response] --> B{Status code?}
    B -->|422| C[Parse errors array]
    C --> D{path matches a known field?}
    D -->|yes| E[setError path, message]
    D -->|no / top-level| F[Show in form-level error banner]
    B -->|401 / 403| G[Redirect to auth, do not touch form state]
    B -->|500 / network error| H[Generic retry banner, keep form state and re-enable submit]
    B -->|2xx| I[Success path]
```
**Caption: the status code decides where the error goes — only 422 maps onto fields; everything else needs a different UI response.**

## The workflow (copy this)

1. **Define the schema once, in the layer that both sides can reach.**
   - Monorepo / same-language stack: a shared `schemas/user.ts` exporting a Zod object, imported by both the React form (via your resolver from lesson 4) and the API route/controller.
   - Cross-language stack: pick one side as source of truth (usually the server, since it's the actual authority) and either codegen the other side's schema from it, or maintain a contract test that runs both schemas against a shared fixture list of valid/invalid payloads and fails CI on any mismatch.
2. **Validate on the server independently, not by trusting a "validated: true" flag.** Never let the client tell the server "this payload already passed validation" — re-run the full schema server-side on every request, no matter what the client claims.
3. **Add server-only rules on top of the shared schema**, for things the client structurally cannot check: uniqueness, cross-record business rules, rate limits, anything requiring a database round trip or a secret the client doesn't have.
4. **On validation failure, return 422 with a stable `{ path, message }[]` shape.** Keep `path` strings identical to your client-side field names — write a test that asserts this if the payloads are complex.
5. **On the client, catch the 422 and route each error to `setError(path, { message })`** (or your library's equivalent). Errors with no matching field path go to a form-level banner, not silently dropped.
6. **Re-enable the submit button and preserve all field values after a 422.** The user should be able to fix one field and resubmit without retyping everything — this is a dirty-state concern from lesson 2, resurfacing here.
7. **Decide what happens to client-side error state versus server-side error state on the next input change.** Typically: editing a field with a server-set error should clear that specific error immediately (optimistic re-trust), while the field re-validates client-side as normal from then on.

## Produce the artifact

Build the trust-boundary layer for one field pair — `email` — end to end, in a way you can extend to the rest of a real form.

**Shared schema** (imagine this file is imported by both a Next.js API route and a React form):

```ts
// schemas/signup.ts
import { z } from "zod";

export const signupSchema = z.object({
  email: z.string().email("Enter a valid email address"),
  password: z.string().min(8, "Password must be at least 8 characters"),
});

export type SignupInput = z.infer<typeof signupSchema>;
```

**Server route** — re-validates independently, adds a server-only uniqueness check, returns the 422 shape:

```ts
// app/api/signup/route.ts
import { signupSchema } from "@/schemas/signup";
import { findUserByEmail, createUser } from "@/lib/db";

export async function POST(req: Request) {
  const body = await req.json();
  const parsed = signupSchema.safeParse(body);

  if (!parsed.success) {
    const errors = parsed.error.issues.map((issue) => ({
      path: issue.path.join("."),
      message: issue.message,
    }));
    return Response.json({ errors }, { status: 422 });
  }

  // Server-only rule: the client has no way to know this in advance.
  const existing = await findUserByEmail(parsed.data.email);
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

**Client submit handler** — validates client-side first (fast path), then maps any server 422 back onto the same fields:

```tsx
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { signupSchema, type SignupInput } from "@/schemas/signup";

function SignupForm() {
  const {
    register,
    handleSubmit,
    setError,
    formState: { errors, isSubmitting },
  } = useForm<SignupInput>({ resolver: zodResolver(signupSchema) });

  const [formError, setFormError] = useState<string | null>(null);

  const onSubmit = async (data: SignupInput) => {
    setFormError(null);
    const res = await fetch("/api/signup", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(data),
    });

    if (res.status === 422) {
      const { errors: serverErrors } = await res.json();
      let mappedAny = false;
      for (const err of serverErrors as { path: string; message: string }[]) {
        if (err.path in data) {
          setError(err.path as keyof SignupInput, { type: "server", message: err.message });
          mappedAny = true;
        }
      }
      if (!mappedAny) setFormError("Something went wrong. Please try again.");
      return; // form values are untouched; user can fix and resubmit
    }

    if (!res.ok) {
      setFormError("Something went wrong. Please try again.");
      return;
    }

    // success: redirect, show confirmation, etc.
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <label htmlFor="email">Email</label>
      <input id="email" {...register("email")} />
      {errors.email && <p role="alert">{errors.email.message}</p>}

      <label htmlFor="password">Password</label>
      <input id="password" type="password" {...register("password")} />
      {errors.password && <p role="alert">{errors.password.message}</p>}

      {formError && <p role="alert">{formError}</p>}

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? "Creating account…" : "Create account"}
      </button>
    </form>
  );
}
```

Notice the two error sources — `zodResolver`'s client-side errors and the server's `setError` calls — land in the exact same `errors.email` slot and render through the exact same `<p role="alert">`. The user cannot tell, and shouldn't be able to tell, which side caught the problem. That indistinguishability is the actual deliverable of this lesson, not the schema-sharing mechanics.

## Pitfalls

- **Trusting a client-side "validated" flag.** Some teams pass a hidden field or header saying validation already ran, and the server skips its own check for performance. This is the exact hole an attacker walks through — always re-validate.
- **Field name drift between client and server.** `zipCode` on the client, `zip_code` on the server (a common casing mismatch when the API is written by a different team or in a different language). The error silently fails to map and the user sees nothing, or it dumps into a generic banner that doesn't say what's wrong.
- **Leaking internal error detail to the user.** A raw database constraint message (`duplicate key value violates unique constraint "users_email_key"`) reaching the UI is both confusing and a minor information leak about your schema. Translate at the API boundary.
- **Clearing all form state on any error.** If a 422 handler resets the whole form instead of just setting field errors, the user has to retype nine correct fields because one was wrong. Preserve everything; only touch the fields with errors.
- **Not distinguishing 422 from 500/network failure.** Code that does `catch { setError('root', 'invalid') }` for every failure mode teaches users the wrong thing when the real problem was your server being down, not their input.
- **Assuming schema sharing means you can skip server validation.** Sharing the schema removes *duplication*, not the requirement to actually run it server-side. A shared-but-unused schema is worse than two independent ones, because it creates false confidence.
- **Forgetting nested/array paths.** `items.2.quantity` style paths for array fields need the same dot-path convention on both sides, and `setError` calls for array items need to match your form library's exact path syntax (React Hook Form wants `items.2.quantity` as a literal string, not `items[2].quantity`, for register-based fields).
- **Skipping this for "trusted" internal tools.** Internal-only admin panels get compromised too, and are frequently the least-validated part of a system because "only our team uses it." Same rules apply.

## Terms used

- **Trust boundary** — the line in a system past which input can no longer be assumed safe; everything crossing it (a network request, in this case) must be re-verified on the far side.
- **422 Unprocessable Entity** — the HTTP status conventionally used for "the request was well-formed but the values failed validation," distinct from 400 (malformed request) and 500 (server fault).
- **Schema sharing** — defining validation rules once, in a form both client and server can consume, instead of maintaining parallel rule sets.
- **Server-only validation** — checks that structurally cannot run client-side because they require data, secrets, or state the client doesn't have (uniqueness, rate limits, permission checks).
- **Error mapping** — the step of taking a server's structured error list and routing each entry to the corresponding form field via a path string.
- **Idempotent re-validation** — running the same validation logic again on the server without assuming or depending on the client having already done it.

## Going deeper

- Read your form library's docs on `setError` (React Hook Form) or `setFieldError`/`setErrors` (Formik) closely — the exact path-string syntax for nested and array fields differs subtly between libraries and is the most common source of "the server error didn't show up" bugs.
- If your stack spans languages (React + Rails, React + Go), look into contract-testing tools (e.g., a shared JSON Schema validated by both a JS validator and the server's native one) so schema drift breaks CI instead of breaking users.
- tRPC and similar RPC-style layers remove most of this lesson's plumbing by construction — the "shared schema" and "typed error mapping" become the same Zod object end to end. Worth knowing this problem mostly disappears in that architecture, at the cost of being locked into a single-language, tightly-coupled client/server.
- Look at how your API framework's validation middleware (e.g., a NestJS `ValidationPipe`, a Rails strong-params + a gem like `dry-validation`) already produces structured error output — you often don't need to hand-roll the 422 shape, just normalize whatever your framework gives you into `{ path, message }[]`.

## Check yourself

<details>
<summary>Answers</summary>

1. **Why is client-side validation insufficient even with a perfectly shared schema?**
   Because the client can always be bypassed (direct API calls, disabled JS, stale cached clients) and because some rules — uniqueness, cross-record checks — require server-side data the client never has access to.

2. **What's the difference between a 400 and a 422 response, and why does the distinction matter for your error-handling code?**
   400 means the request itself couldn't be parsed/understood; 422 means it parsed fine but the values are invalid. Your client should branch differently: 422 triggers field-level error mapping, while 400/500/network failures should show a generic error and never attempt to map errors onto fields.

3. **A server error has `path: "billing_address.zip"` but the client's field is registered as `billingAddress.zip`. What happens, and how would you catch this before it ships?**
   The error silently fails to match any field — it either gets dropped or dumped into a generic banner, and the user never sees which field is wrong. Catch it with a contract test that submits known-bad payloads and asserts the returned error paths exactly match the client's registered field names.

4. **Why shouldn't the server trust a "validated: true" flag sent by the client?**
   Because the client is not a trusted party — anything it sends, including a claim about its own validation status, can be fabricated or bypassed entirely by calling the endpoint directly.

5. **After a 422 response, what should happen to the values the user already typed into the other, valid fields?**
   They should be preserved exactly as typed. Only the fields named in the server's error list get new error state; nothing should be cleared or reset, so the user can fix the one problem and resubmit without retyping everything.

</details>

## TL;DR

- Client validation is a UX courtesy; server validation is the only real guarantee — the server must always re-validate independently, never trust a client-side "already validated" signal.
- Share the schema definition (same object in a monorepo, or a codegen'd/contract-tested pair across languages) to kill rule duplication and drift, not to justify skipping server checks.
- Some rules can only run server-side (uniqueness, cross-record, secrets) — these are inherent, not a smell.
- Return validation failures as 422 with a stable `{ path, message }[]` shape; keep `path` strings byte-identical to your client's field names.
- Map server errors onto the form with the same `setError`/`setFieldError` call path you use for client-side errors, so the user can't tell which side caught the problem.
- Branch error handling on status code: 422 → map to fields, 401/403 → auth flow, 500/network → generic retry banner, and never touch the form's typed values on any of these paths except to add error messages.
- Translate internal error detail (DB constraint names, error codes) into user-facing copy at the API boundary — never let it leak to the UI.
- A shared-but-unenforced schema is a false sense of security; the deliverable of this lesson is indistinguishable error UX across the trust boundary, not just less duplicated code.
