# L05 — Application Logic Doesn't Trust Its Own Frontdoor

## Intuition

Here's a bug that has shipped, in some form, at almost every company that builds a multi-tenant API: the route is protected. `@requireAuth` runs first, so you must have a valid session. `@requireOrgMembership` runs second, so you must belong to *some* org. The handler looks clean. And then, three lines into the function, it does this:

```
const invoice = await db.query('SELECT * FROM invoices WHERE id = $1', [invoiceId]);
return res.json(invoice);
```

Nothing here checks whether the invoice belongs to *your* org. It checks that you're logged in, and it checks that you're a member of some org — and then it fetches whatever row you asked for by primary key and hands it back. Change `42` to `43` in the URL and you're reading someone else's invoice. This is IDOR — insecure direct object reference, now formally OWASP API Security's API1: Broken Object Level Authorization (BOLA), the #1 risk in that list two revisions running. It is, by a wide margin, the most common real-world violation of everything this guide has taught so far, because it slips through a very specific hole: every layer *upstream* did its job. The perimeter (L03) did its job. The route middleware (L04) did its job — it verified who you are and that you're a legitimate, authenticated member of an org. Nobody's control "failed" in the sense of being buggy. The gap is that nobody ever wrote the control that answers the actual question the request is asking: **is this specific record yours?**

That question can only be answered in one place: inside the code that touches the data. Not at the edge — the edge doesn't know what an invoice is. Not at the route — by the time route-level authorization runs, it usually only knows "this caller belongs to org X," not "this caller is asking for a record that also belongs to org X." The only code that has both pieces of information — who's asking, and what they're asking for — is the application logic sitting directly on top of the data access. If that code doesn't check, nothing does.

This exact bug class has burned real companies at real scale, not just toy examples. The USPS "Informed Visibility" API (reported by KrebsOnSecurity in 2018) let any authenticated account query account details for roughly 60 million other users, because the API trusted the caller's authentication but never checked whether the account ID in the request belonged to the caller making it. Peloton's API (reported by Pen Test Partners in 2021) let any authenticated user pull other users' private profile data — age, location, workout history — by requesting it directly from the API, regardless of what the privacy settings in the app showed, because the mobile app's privacy toggle was a display filter, not an authorization check the server re-enforced. Both incidents have the identical anatomy as the invoice example above: authentication worked fine, and the object-level check simply didn't exist.

This lesson is the one where "no single point of trust" (L01) gets applied to the layer everybody assumes is *already* the last word: your own business logic. The mental model to build here is uncomfortable but correct: your application code should not trust that the route it's called from did its job. Not because you distrust your own teammates — because someday that same function will get called from somewhere that never went through that route. A new admin endpoint. A background job. A GraphQL resolver that reuses your service layer but skips your REST middleware entirely. A support tool. A script someone runs from a laptop. Every one of those is a legitimate caller that doesn't pass through the "frontdoor" you built the route-level check into. If authorization only lives at the frontdoor, every other door in the house is unlocked.

## What's actually happening

Route-level authorization (L04) answers a narrow question well: *is this caller allowed to hit this endpoint at all?* Authenticated or not. Member of this org or not. Has this role or not. That's necessary, and it's usually where the coarse-grained access control lives, because it's the one place every HTTP request is guaranteed to pass through.

But route-level checks almost never answer the fine-grained question: *is this caller allowed to touch this specific record?* That question requires two pieces of information that route middleware typically doesn't have together: the caller's authoritative identity/scope (which the middleware *does* know — it's the whole point of L04), and the actual ownership data of the record being requested (which usually only becomes known once you've queried it — which is the job of application logic, one layer further in). The mismatch is structural: authorization at the route boundary is checked *before* you know which record you're touching; authorization at the object level can only be checked *after*. That gap between "before" and "after" is exactly where BOLA bugs live, and it's why this has to be its own layer instead of "just do route-level checks more carefully."

This is also where the L01 distinction between **structural** and **compensating** controls gets a second, sharper application. At the whole-system level, an app-logic ownership check is a *structural* addition relative to the route layer: it's a second, independently enforced boundary, so a route-level bypass doesn't automatically become a data breach — the request still has to clear a second, different check before touching the record. That's real depth, not redundancy, because the two checks fail for different reasons (a route misconfiguration doesn't also break the app-logic check, and vice versa).

But *inside* the app-logic layer itself, you have a second choice to make, and it's worth being deliberate about it:

- **Compensating-style app-logic check** — fetch the record, then verify ownership in an `if` statement, then throw if it doesn't match:
  ```
  const invoice = await db.query('SELECT * FROM invoices WHERE id = $1', [id]);
  if (invoice.org_id !== user.orgId) throw new NotFoundError();
  return invoice;
  ```
  This works, but it has the same failure mode as any procedural check: it's one `if` statement away from being silently deleted in a future refactor, and nothing about the function signature stops a new caller from skipping it. It's a check that happens to run — not a check that has to run.

- **Structural-style app-logic check** — bake the scope into the query itself, so a row belonging to a different org is never even fetched, let alone returned:
  ```
  const invoice = await db.query(
    'SELECT * FROM invoices WHERE id = $1 AND org_id = $2',
    [id, user.orgId]
  );
  if (!invoice) throw new NotFoundError();
  return invoice;
  ```
  Now the unauthorized row is not a value that flows through your program and gets caught by a conditional — it's a row that was never returned by the database at all. There's no "and then check it" step to forget, because the wrong data physically isn't in the result set to leak by accident (a debug `console.log(invoice)` before the check would have logged the victim's data in the first version; it can't in the second).

Neither version is "wrong" — both stop the attack in the example above. But the structural version degrades more gracefully under the kind of pressure real codebases are actually under: someone adding a field, someone copy-pasting this function as a template for a new one, someone adding a fast-path "for internal use" that skips a few lines. The lesson to internalize is: **prefer making the unauthorized state unrepresentable over remembering to check for it.** Where you can't (complex, multi-record, or cross-entity business rules rarely reduce to a single `WHERE` clause), you fall back to explicit checks — but you write a test that would catch someone deleting them, which is exactly what the artifact in this lesson does.

The scope of "application logic doesn't trust its own frontdoor" is bigger than row ownership, too. It covers any business rule that a UI enforces for user experience but that the server must independently re-enforce because the UI is not a trust boundary (L02): an order can't ship before payment is captured, a discount code can't be applied twice, an invoice can't be edited after it's been finalized, a user can't downgrade a plan mid-cycle in a way that violates a proration rule. Every one of these is enforced somewhere convenient in the frontend (grayed-out buttons, disabled form fields, client-side state machines) — and every one of them must *also* be enforced at the point in the backend where the mutation actually happens, because an attacker who skips the UI entirely and calls the API directly doesn't inherit any of those constraints for free.

A concrete non-ownership example, because it's easy to walk away from this lesson thinking "app-logic checks" only means "check `org_id`": a billing UI disables the "Cancel Order" button once an order's status is `shipped`, because canceling a shipped order is a refund-and-reverse-logistics workflow the simple cancel endpoint was never built to handle. If the cancel endpoint itself doesn't independently check the order's current status, disabling the button did nothing for an attacker (or just a user with a saved bookmark, or a race condition where two tabs are open) who calls `POST /orders/:id/cancel` directly:

```ts
// Vulnerable: state transition enforced only by the UI hiding the button
export async function cancelOrder(user: AuthenticatedUser, orderId: string) {
  const order = await db.query('SELECT * FROM orders WHERE id = $1 AND org_id = $2',
    [orderId, user.orgId]);
  if (!order) throw new NotFoundError();
  await db.query('UPDATE orders SET status = $1 WHERE id = $2', ['cancelled', orderId]);
}

// Fixed: the state transition is guarded in the function that performs it
export async function cancelOrder(user: AuthenticatedUser, orderId: string) {
  const order = await db.query('SELECT * FROM orders WHERE id = $1 AND org_id = $2',
    [orderId, user.orgId]);
  if (!order) throw new NotFoundError();
  if (order.status === 'shipped' || order.status === 'delivered') {
    throw new InvalidStateError(`cannot cancel an order in status "${order.status}"`);
  }
  await db.query('UPDATE orders SET status = $1 WHERE id = $2', ['cancelled', orderId]);
}
```

Same shape as the ownership fix — the check lives in the function that performs the mutation, not in whatever UI happened to call it — and it gets the same treatment in the artifact below: a test that calls `cancelOrder` directly on a `shipped` order and asserts it's rejected, independent of whether any frontend button was ever rendered.

The following table is the fast way to reason about which layer catches which failure, and it's worth filling in for your own system the way L01's workflow asked you to trace a breach path:

| Failure mode | Caught by route/API layer (L04)? | Caught by app-logic layer (L05)? |
|---|---|---|
| New endpoint ships without `requireOrgMembership` middleware | No — this *is* the gap | Yes, if the service function scopes its own query |
| Service function reused by a GraphQL resolver or cron job that never runs route middleware | N/A — request never passed through a route | Yes, if the function requires scope as an argument rather than trusting a global request context |
| Attacker edits `:orgId` in the URL to match a record they don't own | Only if route-level checks fetch the record too (rare — usually they only check membership in *some* org) | Yes — this is exactly the case this lesson's artifact tests |
| UI hides a "Cancel" button for shipped orders; attacker calls the endpoint directly | No — routing/authn has nothing to do with order state | Yes, if the mutation function checks `order.status` itself |
| SQL injection corrupts the `WHERE` clause of the scoping query | No | No — a structural query-level check can't defend against a query construction bug; this is why parameterized queries (a different, earlier control) still matter |
| Attacker obtains a *valid* admin credential | No — the route check passes legitimately | Not by an ownership check — admins are supposed to cross scopes; this failure mode needs audit logging and approval workflows (L09), not another authorization gate |

That last row matters: app-logic checks close the "route said yes but shouldn't have" gap and the "nobody's route checked at all" gap. They do not substitute for detecting a legitimately-issued but abused credential — that's a different lesson's job (L09), and conflating the two is a common way teams over-trust this layer once it's built.

## The workflow

**Step 1 — Enumerate the functions that read or write records tied to an owner (a user, an org, a tenant, an account).**
Walk your data access / service layer, not your routes. For each function that takes an ID and returns or mutates a record, ask: does *this function's own body* verify that the caller is authorized for *this specific record*, using data the function itself looks up — or does it just trust that whoever called it already checked?

**Step 2 — For each one, identify what it currently trusts implicitly.**
Common answers: "it trusts that only the `GET /invoices/:id` route calls this, and that route has `requireOrgMembership` in front of it." That's an implicit trust relationship between two pieces of code that live in different files, are owned by different reviewers, and have no compiler or type system enforcing that they stay in sync. Name it explicitly — writing it down is usually enough to make the risk obvious.

**Step 3 — Identify the authoritative source for both sides of the comparison.**
This step is where people get it subtly wrong. The caller's scope must come from something verified server-side — a session record, a decoded-and-verified JWT claim, a DB lookup keyed off the authenticated user ID. It must **not** come from a client-supplied value that merely *looks* authoritative, like a `:orgId` path parameter or a body field, even though it's tempting to write `if (invoice.orgId !== req.params.orgId)` and call it done — that check just compares two attacker-influenceable values against each other and can be trivially satisfied by editing both. The record's ownership data comes from the datastore, fetched independently of anything the caller sent. The check is: *authoritative caller scope* vs. *authoritative record ownership* — never *client-supplied value* vs. *client-supplied value*.

**Step 4 — Add the check at the point of access, preferring the structural form (scope baked into the query/mutation) over the compensating form (fetch-then-check) wherever the shape of the operation allows it.** For multi-step business rules that can't reduce to a `WHERE` clause (state-machine transitions, cross-record invariants), write an explicit guard function and call it at the top of every mutation path, not just the one the current route happens to use.

**Step 5 — Write the negative test that proves the app-logic layer is the thing actually stopping the attack, not the route.** This is the artifact. Concretely: construct the request (or call the service function directly) in a way that *simulates the route-level check having already failed or been removed*, and assert the unauthorized action is still blocked. If your test suite only ever exercises the full, correctly-wired route, you have never actually verified that the app-logic check does anything — you've only verified that two independent controls both happen to agree, which tells you nothing about what happens when one of them doesn't.

**Step 6 — Repeat for write paths before read paths.** A read-path BOLA leaks data; a write-path BOLA (update, delete, state transition) lets an attacker corrupt or destroy someone else's data, which is almost always worse and is exactly as commonly missed — people remember to scope `GET /invoices/:id` and forget to scope `DELETE /invoices/:id` right next to it.

## Produce the artifact

Using the running example (swap in your own domain object if you're doing this against a real codebase — the shape is identical):

**1. The vulnerable code**, before this lesson's change — a route with correct authentication and org-membership middleware, but a service function that fetches by bare primary key:

```ts
// routes/invoices.ts
router.get('/api/orgs/:orgId/invoices/:invoiceId', requireAuth, requireOrgMembership,
  async (req, res) => {
    const invoice = await invoiceService.getInvoice(req.params.invoiceId);
    if (!invoice) return res.status(404).json({ error: 'not found' });
    res.json(invoice);
  });

// services/invoiceService.ts
export async function getInvoice(invoiceId: string) {
  return db.query('SELECT * FROM invoices WHERE id = $1', [invoiceId]); // no ownership check
}
```

**2. The fix — an in-function ownership check at the point of data access.** Note the service function's signature changes to *require* the authenticated user's authoritative scope as an argument — you cannot call this function without supplying it, which is a small structural nudge on top of the structural query change:

```ts
// services/invoiceService.ts
export async function getInvoice(user: AuthenticatedUser, invoiceId: string) {
  const invoice = await db.query(
    'SELECT * FROM invoices WHERE id = $1 AND org_id = $2',
    [invoiceId, user.orgId], // user.orgId comes from the verified session, never from req.params
  );
  if (!invoice) throw new NotFoundError(); // same response whether the row doesn't exist
  return invoice;                          // or exists but isn't yours — don't leak existence
}
```

```ts
// routes/invoices.ts
router.get('/api/orgs/:orgId/invoices/:invoiceId', requireAuth, requireOrgMembership,
  async (req, res) => {
    try {
      const invoice = await invoiceService.getInvoice(req.user, req.params.invoiceId);
      res.json(invoice);
    } catch (e) {
      if (e instanceof NotFoundError) return res.status(404).json({ error: 'not found' });
      throw e;
    }
  });
```

**3. The test — disable the route-level check and confirm the app-logic check alone still blocks the action.** Build the test Express app with `requireOrgMembership` swapped for a no-op, simulating exactly the failure mode this whole lesson is about (someone forgets it on a new route, a refactor drops it, a second router mounts the same handler without it):

```ts
// invoiceService.authz.test.ts
function buildTestApp({ skipOrgCheck = false } = {}) {
  const app = express();
  app.use(mockAuthMiddleware); // still establishes identity — that's a separate boundary (L04)
  app.get(
    '/api/orgs/:orgId/invoices/:invoiceId',
    skipOrgCheck ? (_req, _res, next) => next() : requireOrgMembership, // <-- the disabled gate
    invoiceRouteHandler,
  );
  return app;
}

test('app-logic ownership check alone blocks cross-org read when the route gate is disabled', async () => {
  const app = buildTestApp({ skipOrgCheck: true }); // simulates the misconfiguration directly

  const res = await request(app)
    .get('/api/orgs/org_evil/invoices/inv_belongs_to_org_good')
    .set('Authorization', `Bearer ${tokenFor(attackerInOrgEvil)}`);

  expect(res.status).toBe(404); // blocked one layer deeper, with the route-level gate off
});

test('same guarantee holds calling the service function directly, bypassing HTTP entirely', async () => {
  await expect(
    invoiceService.getInvoice(attackerInOrgEvil, 'inv_belongs_to_org_good'),
  ).rejects.toThrow(NotFoundError);
});
```

If either test fails, you've proven the opposite of what you set out to prove: that the app was relying solely on the route-level control, i.e., exactly the single point of trust this lesson exists to eliminate. Save the code diff and the test file together — the diff without the test is a claim; the test is the evidence.

Before you call the artifact done, check it against this list — every "no" is a follow-up, not a blocker, but you should know which ones you're accepting:

- [ ] The check uses the caller's *authoritative* scope (session/token-derived), not a client-supplied parameter with the same name.
- [ ] The check lives in the service/data-access function, not only in the route handler, so every current and future caller gets it for free.
- [ ] "Doesn't exist" and "exists but not yours" return the same status and body shape.
- [ ] Where the operation shape allows it, the scope is baked into the query/mutation itself (structural) rather than checked after the fact (compensating).
- [ ] The negative test simulates the route-level (or UI-level) gate being absent and asserts the app-logic layer still blocks the action on its own.
- [ ] Write paths (update/delete/state-transition) got the same treatment as the read path, not just the endpoint you started with.

## Pitfalls

**Trusting client-supplied identifiers as if they were the authorization decision.** `if (invoice.orgId !== req.params.orgId)` looks like a check but compares two values the attacker controls against each other. The caller's side of any authorization comparison must come from server-verified session/token state, never from the URL, body, or headers.

**Scoping the list endpoint but not the get-by-id endpoint.** `GET /invoices` often gets written with `WHERE org_id = $1` from day one because someone consciously thought about "which invoices does this org see." `GET /invoices/:id`, added later by someone else, gets written as "fetch the one they asked for" and the scoping is silently dropped. Audit every single-record accessor separately from your list/search endpoints — they drift independently.

**Returning 403 for "not yours" and 404 for "doesn't exist."** This distinction feels more informative but turns your fix into an oracle: an attacker can now enumerate which IDs exist in the system by watching which status code comes back, even though they still can't read the contents. Return 404 for both cases, as in the example above.

**Putting the check in the controller/route handler instead of the service or data-access function.** If the check lives in the Express handler, it protects exactly that one route. The next caller of `invoiceService.getInvoice()` — a GraphQL resolver, a cron job that regenerates PDFs, an internal RPC from another service, a support-tooling script — calls the service directly and gets none of it. The check has to live at the lowest common point every caller passes through, which is usually the service or repository layer, not the route.

**Mass assignment / over-posting undoing the check you just wrote.** A handler that does `Object.assign(invoice, req.body)` or `invoice.update(req.body)` before saving lets an attacker set `orgId`, `ownerId`, or `status` directly in the request body, potentially overwriting the very field your ownership check depends on. Explicitly allowlist which fields a mutation is allowed to touch; never spread an untrusted body onto a persisted record.

**Assuming a green test suite proves the check exists.** A test that only ever exercises the fully-wired, correctly-configured route proves the *system* works when every layer is present and correct — it says nothing about what happens when one layer isn't. Without the specific negative test in this lesson (route gate disabled, app-logic check exercised in isolation), a future refactor can delete the `AND org_id = $2` clause and every existing test will still pass.

**Treating "we have Postgres row-level security" as a substitute for app-logic checks.** RLS (covered as a backstop in L06) is an excellent structural control for pure row-ownership rules and is worth having in addition to this layer — but it can't express "an order can't transition to `shipped` before `payment_captured`," or any rule spanning multiple tables or requiring business context. App logic still owns those, and RLS owning simple ownership doesn't remove the need to re-check ownership explicitly wherever a query might, for performance or legacy reasons, run under a role that bypasses RLS (e.g., a superuser connection pool).

**Checking the parent record but not the nested ones fetched alongside it.** An endpoint that correctly scopes `GET /invoices/:id` to the caller's org can still leak data through a related-resource fetch bolted on later — `GET /invoices/:id/line-items` or `GET /invoices/:id/attachments` — if that second function re-derives access from the invoice ID alone instead of re-running the same ownership check. Ownership checks don't inherit across relationships automatically just because the parent object was checked somewhere upstream in the request.

**Fixing the endpoint you noticed and not its siblings.** BOLA bugs cluster: if `GET /invoices/:id` was missing the check, `PATCH /invoices/:id`, `DELETE /invoices/:id`, and any bulk/export variant (`GET /invoices/export?ids=1,2,3`) were very likely written by the same pattern and are very likely missing it too. Treat one found instance as a signal to grep the codebase for every other function with the same "fetch by bare ID" shape, not as a single ticket to close.

## Terms used

- **In-depth app-logic checks** — authorization and business-rule enforcement written into the code path that actually touches the data, independent of whatever authorization already happened at the route or gateway layer.
- **Structural vs. compensating controls (applied at the app-logic layer)** — a scope baked into the query itself (`WHERE org_id = $2`) is structural: the wrong row is never fetched, so there's no "and then check it" step to skip. A fetch-then-`if`-check is comparatively compensating in style: it works, but nothing stops a future edit from silently removing the `if`.
- **IDOR / BOLA (Broken Object Level Authorization)** — the vulnerability class this lesson defends against: a caller supplies an identifier for a record they don't own, and the server returns or mutates it because only the caller's identity, not the caller's relationship to that specific record, was checked.
- **Authoritative context vs. client-supplied context** — the caller's scope (org, role, ownership) must come from server-verified state (session, verified token claims, a DB lookup keyed on the authenticated identity); a URL parameter or body field with the same name is not a substitute, even when it happens to be correct most of the time.
- **Fail closed** — when an app-logic check can't confirm authorization (record not found, ownership mismatch, ambiguous state), the default response is denial, and denial for "not yours" should look identical to denial for "doesn't exist" to avoid becoming an enumeration oracle.
- **Mass assignment / over-posting** — binding an entire request body onto a persisted record without an explicit field allowlist, which can let an attacker overwrite fields (like an ownership column) that an authorization check elsewhere depends on.

## Going deeper

- Read the OWASP API Security Top 10 entry for API1:2023 Broken Object Level Authorization in full — it's the formal, cross-industry name for the exact bug class this lesson's artifact fixes, with a broader set of real-world example payloads than the single example here.
- Skim `../authorization/_index.md` for the general access-control vocabulary (RBAC, ABAC, ReBAC) this lesson assumes — the ownership check here is the simplest possible case of relationship-based access control (a user's relationship to a specific resource), and more complex domains will need the fuller model.
- Skim `../owasp-top-10/_index.md` A01 (Broken Access Control) — the umbrella category, useful for seeing how BOLA relates to other access-control failures like privilege escalation and forced browsing that this lesson doesn't cover directly.
- Skim `../domain-driven-design/_index.md` on aggregates and invariants — the "business rule enforced in a state machine, not just a UI wizard" half of this lesson is exactly what an aggregate boundary is supposed to guarantee: an entity cannot be persisted in a state that violates its own invariants, regardless of which code path tried to mutate it.
- Read forward to `./L06-data-at-rest-last-line.md` for Postgres row-level security as the structural backstop underneath this layer — RLS and the app-logic check in this lesson are deliberately redundant with each other on pure ownership rules, which is the point: two independently-implemented controls, not one control implemented twice.
- Read back to `./L04-the-api-boundary.md` for the route/gateway-level check this lesson assumes exists and is deliberately testing what happens when it doesn't; and to `./L02-never-trust-the-client.md` for why UI-level business-rule enforcement (disabled buttons, client-side wizards) never counts as the check this lesson requires.
