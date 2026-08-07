# L02 — Never Trust the Client

**One-line:** Map every control living in the browser or app and prove each one is UX, not a security boundary, by bypassing your own client-side validation.

## Intuition

Picture a bank with a beautiful lobby: velvet ropes guide customers into an orderly line, a sign says "Please have your ID ready," and a friendly greeter double-checks people look presentable before they approach a teller. None of that is security. The vault door, the teller's ID check, the cameras — that's security. The lobby just makes the *legitimate* experience smooth. If a robber ignores the velvet rope and walks straight to the vault, the rope did nothing, because it was never designed to stop anyone determined to skip it.

Your frontend is the lobby. HTML `required` attributes, JavaScript regex validation, disabled buttons, grayed-out menu items, client-side role checks that hide an "Admin" tab — all of it is velvet rope. It exists to make life pleasant for people using your app as intended. It does not exist, and cannot exist, to stop someone who opens DevTools, or scripts a `curl` request, or decompiles your mobile APK and calls your API directly.

The mental model that makes this click: **the client is not "your" code once it leaves your server.** The instant a browser downloads your JavaScript or a phone installs your app, that code runs on hardware you don't control, in a process the user (or an attacker impersonating the user) can pause, edit, and replay at will. You are not shipping a program to a trusted employee. You are handing a stranger a printed copy of your rulebook and a pair of scissors, then asking them to please not cut anything out. Some won't. Plan for that.

This lesson is the second rung of defense-in-depth precisely because it's the most commonly skipped one. Teams that "get" TLS and firewalls (L03) and think hard about data encryption (L06) still routinely ship a `POST /api/transfer` endpoint that trusts a `amount` field the frontend "already validated," or an `isAdmin` flag the frontend "already checked." The lesson isn't a new technology — it's a discipline: for every control you can find in the client, ask "what happens if this exact byte stream arrives from someone who read the client's source code first?" If the answer is "bad things," you have a trust-boundary violation, not a security control.

## What's actually happening

Every piece of client-side logic falls into exactly one of two buckets, and the entire skill of this lesson is sorting your app's controls correctly:

**Bucket 1 — UX conveniences.** These improve the experience for honest users and cost you nothing if bypassed, because the server independently enforces the same rule (or the rule genuinely doesn't matter for security). Examples: a live "8/280 characters" counter on a tweet box, a date picker that won't let you pick the past, an autocomplete dropdown, a "Continue" button that's disabled until all fields are filled.

**Bucket 2 — Trust-boundary violations disguised as UX.** These *look* identical to bucket 1 but the server has no independent check, so bypassing the client bypasses the entire rule. Examples: a checkout page that computes `total = price * quantity` in JavaScript and the server just charges whatever `total` it's sent; a "Save Draft" vs. "Publish" toggle where only the frontend decides which API call fires, but the publish endpoint doesn't re-check the user's role; a multi-step wizard where step 3 assumes step 1 and 2 already validated eligibility, because the frontend "wouldn't let you get to step 3 otherwise."

The trust boundary is the precise line where a request crosses from a zone you don't control (the user's device) into a zone you do (your server process). Everything on the far side of that line — every header, every field, every cookie, every claimed role — is attacker-controlled input until your server proves otherwise on *this* request. Not "proved once during login." Not "proved by the fact that the UI didn't offer a way to send this." Proved right now, on the bytes that just arrived.

Here's the part that trips people up: the client-side check often isn't *wrong*, it's just *unaccompanied*. A JavaScript check `if (age < 18) return error` is genuinely useful — it gives instant feedback without a round trip. The mistake isn't writing that check. The mistake is treating its existence as evidence the server doesn't also need `if (age < 18) return 403`. Defense in depth doesn't mean "delete the client check" — it means "the client check is optional decoration on top of a server check that would produce the identical correct outcome even if the client check had never been written."

A concrete example, worked all the way through. A SaaS app has a "Team Plan" upgrade flow:

```
Client (React):
  const price = plan === 'team' ? 49 : 9;
  fetch('/api/checkout', {
    method: 'POST',
    body: JSON.stringify({ plan, price })   // <-- price sent by client!
  });

Server (Express):
  app.post('/api/checkout', (req, res) => {
    const { plan, price } = req.body;
    charge(req.user.stripeId, price);        // <-- trusts client's price
  });
```

This isn't a hypothetical — it's one of the most common findings in real bug bounty reports. The client-side `price` computation is bucket 1 UX (shows the right number on the button) that got mistaken for bucket 2 authority (the server *charges* that number). The fix isn't fancier client code. It's deleting the server's dependency on the client-supplied value entirely:

```
Server (Express):
  const PRICES = { team: 4900, solo: 900 };  // cents, source of truth lives here
  app.post('/api/checkout', (req, res) => {
    const { plan } = req.body;
    const price = PRICES[plan];               // server derives its own price
    if (!price) return res.status(400).send('invalid plan');
    charge(req.user.stripeId, price);
  });
```

Notice what changed: the server stopped reading `price` from the request at all. That's the general pattern for closing this class of bug — not "add a check that the price matches," but "stop accepting the value as input in the first place" whenever the server is capable of deriving it independently. When the server truly can't derive a value itself (e.g., free-text a user is submitting), the fix is re-validation on the server using the same or stricter rules the client used, never an assumption that the client already enforced them.

A quick sorting reference, because the same UI pattern shows up in wildly different risk buckets depending on what's behind it:

| Client-side control | Looks like | Actually bucket 1 or 2? | Why |
|---|---|---|---|
| "8/280 characters" live counter | Validation | 1 — UX | Server independently truncates/rejects over-length input; no security consequence either way |
| Disabled "Submit" until required fields filled | Validation | 1 — UX, *if* server also 400s on missing fields | Common mistake: server assumes fields are present because the button was disabled |
| Hidden "Admin" nav item for non-admins | Access control | 2 — trust violation | Route/API behind it must independently check role; hiding a link doesn't protect the link |
| Client computes cart total / discount | Business logic | 2 — trust violation | Server must recompute from server-side price + discount tables, never accept a submitted total |
| `<input type="file" accept=".png,.jpg">` | Input restriction | 2 — trust violation | `accept` is a UI filter only; server must verify actual file content/magic bytes, not filename extension |
| Client-side router guard (`<ProtectedRoute>`) redirects unauthenticated users | Access control | 2 — trust violation | Guards the *page render*, not the API calls the page makes; APIs need their own auth check |
| Date picker won't allow past dates | Validation | 1 — UX, *if* server also rejects past dates where it matters (e.g., backdating an invoice) | If backdating has financial impact, this flips to bucket 2 |
| Multi-step wizard gating step 3 on steps 1–2 | Business logic | 2 — trust violation | Nothing stops a direct POST to the step-3 endpoint; server must check that prerequisite state actually exists in the database |

The pattern in the "actually bucket 2" rows: whenever the *consequence* is state that persists, money that moves, or access that's granted, the client control was always decorative, no matter how convincing it looked in the browser.

Two modern surfaces deserve a specific callout because teams reach for "the client already handled it" reasoning even more readily there than in plain REST:

**GraphQL.** A single query can traverse nested resolvers — `user { organization { invoices { lineItems } } }` — and it's easy to authorize the top-level field (`user`) while forgetting that `invoices` and `lineItems` are separate resolvers reachable through *other* query shapes too, including ones the frontend never sends but a raw `curl -X POST /graphql -d '{"query": "..."}' ` absolutely can. Every resolver that returns sensitive or scoped data needs its own authorization check; "the frontend's queries are always shaped safely" is a client-trust assumption wearing a different outfit.

**WebSockets and real-time apps.** A multiplayer game or collaborative editor often has the client emit events like `{ type: 'MOVE', playerId, x, y }` and the server just broadcasts them to other clients. If the server doesn't verify `playerId` matches the authenticated connection, or that the move is legal, any client can emit events *as* another player — this is the exact same trust-boundary violation as the HTTP examples above, just over a persistent socket instead of a request/response cycle. The socket handshake authenticating the connection once does not mean every subsequent message on that socket is trustworthy; each message is a fresh crossing of the trust boundary and needs its own check.

## The workflow

A repeatable process for auditing "never trust the client" on any feature, screen, or API:

1. **Inventory every client-side control.** Walk the feature and list every place the frontend enforces, hides, disables, or computes something: form validation, disabled buttons, hidden nav items, role-gated UI, computed totals, client-side routing guards, feature flags read in JS, file-type checks before upload.

2. **For each control, ask: "If I skip the UI and hit the API directly with the disallowed value, what does the server do?"** This is the single question that separates bucket 1 from bucket 2. Don't reason about it abstractly — actually send the request (see "Produce the artifact" below).

3. **Classify the result.**
   - Server independently rejects/recomputes correctly → bucket 1, UX only, no action needed.
   - Server accepts the attacker-controlled value and acts on it → bucket 2, trust-boundary violation, must fix.

4. **For every bucket 2 finding, identify who owns re-validation.** Usually one of: input validation at the API boundary (L04), authorization/business-rule checks in application logic (L05), or a schema/type contract (e.g., OpenAPI + a validating middleware) that rejects unknown or out-of-range fields before they reach business logic.

5. **Fix by narrowing trust, not by adding client checks.** The fix lives on the server: recompute instead of trust, look up instead of accept, re-check the session's real role instead of a client-asserted one. Add or strengthen client-side checks only afterward, purely for UX responsiveness — never as the fix itself.

6. **Write the regression as a server-side test, not a UI test.** A Cypress test that "can't get to step 3 without eligibility" proves the UI is polite. It proves nothing about security. The regression test must hit the API directly, bypassing the UI, exactly like an attacker would.

A useful heuristic while inventorying: **anything that determines money, identity, permission, or ownership is automatically bucket-2-suspect until proven otherwise.** Character counters and date pickers are almost always fine. Price, role, `userId`/`ownerId`, quantity, discount codes, and "which record am I allowed to touch" are the recurring offenders.

Where the fix lands depends on what kind of trust was misplaced — this is also a preview of the lessons downstream in this guide:

| What the client got to decide | Where the server-side fix actually belongs |
|---|---|
| Shape/type/presence of a field (missing, wrong type, too long) | Schema validation at the API boundary (L04) |
| Whether the current *user* is allowed to do this at all | AuthN/session verification at the API boundary (L04) |
| Whether the current user is allowed to do this to *this specific record* | Authorization/ownership check inside application logic (L05) |
| A computed value (price, total, eligibility) | Recomputation inside application logic, ignoring the submitted value (L05) |
| Whether a record should even be reachable/decryptable by this caller | Access control enforced at the data layer as a last backstop (L06) |

This table is also a diagnostic: if you find a bucket-2 violation and can't answer "which of these five rows is it," you haven't finished classifying the bug yet.

## Produce the artifact

The artifact is a small exploit script plus a one-line note on the fix. Below is a worked example against a fictional "update profile" endpoint that has a client-side check preventing non-admins from editing the `role` field — a classic mass-assignment / privilege-escalation pattern.

The vulnerable client code (for context, not part of the artifact):

```js
// frontend only shows the role selector to admins, and the form
// only ever submits `role` if that selector is visible
if (currentUser.role === 'admin') {
  formData.role = selectedRole;
}
fetch('/api/users/42', { method: 'PATCH', body: JSON.stringify(formData) });
```

The exploit script — a raw HTTP request that skips the frontend entirely and sends the field the UI would never let a non-admin send:

```bash
#!/usr/bin/env bash
# exploit_role_escalation.sh
# Target: PATCH /api/users/:id — client hides the `role` field from
# non-admins, but does the server independently check who's allowed
# to set it?

TARGET="https://staging.example.com/api/users/42"
SESSION_COOKIE="session=eyJhbGciOiJIUzI1NiJ9...low-priv-user-token"

curl -i -X PATCH "$TARGET" \
  -H "Content-Type: application/json" \
  -H "Cookie: $SESSION_COOKIE" \
  -d '{
    "name": "Ben S.",
    "role": "admin"
  }'

# Expected if the server is safe:  403 Forbidden (or the response body
#   silently drops/ignores the `role` key and the user's role is
#   unchanged on re-fetch).
# Actual observed result: 200 OK, and GET /api/users/42 now returns
#   "role": "admin" for a session that started as "role": "member".
```

A companion verification step, because "the response looked like an error" isn't proof — you confirm state actually changed:

```bash
curl -s "$TARGET" -H "Cookie: $SESSION_COOKIE" | jq '.role'
# before exploit: "member"
# after exploit:  "admin"   <-- confirms the bypass actually worked
```

**One-line note on the server-side check that should have caught it:** the `PATCH /api/users/:id` handler must strip or reject any `role` field in the request body unless `req.session.user.role === 'admin'` is independently verified server-side on *this* request — role changes should go through a separate, explicitly-authorized `PATCH /api/users/:id/role` endpoint rather than being accepted as just another field on a general profile update, so the sensitive field can never ride along with an unrelated form submission (a mass-assignment guard, effectively an allowlist of PATCH-able fields per caller role).

This artifact generalizes directly: swap the endpoint, cookie, and payload for whatever bucket-2 control your inventory turned up (price, quantity, `ownerId`, discount percentage, file MIME type) and the same shape — raw request bypassing the UI, before/after state check, one-line root-cause note — is your deliverable for that finding.

A second worked example, because price/quantity tampering has a slightly different shape than role escalation — here the UI never even shows the vulnerable field, it's just present in the API contract because a developer copy-pasted a generic "update order" payload:

```bash
#!/usr/bin/env bash
# exploit_price_tamper.sh
# Target: POST /api/cart/checkout — checkout UI always sends the
# server-computed unit price back verbatim, so nothing in the client
# ever *tries* to change it. That's exactly why nobody noticed the
# server also accepts it if you do.

TARGET="https://staging.example.com/api/cart/checkout"
SESSION_COOKIE="session=eyJhbGciOiJIUzI1NiJ9...buyer-token"

curl -i -X POST "$TARGET" \
  -H "Content-Type: application/json" \
  -H "Cookie: $SESSION_COOKIE" \
  -d '{
    "items": [
      { "sku": "WIDGET-4K", "quantity": 1, "unitPriceCents": 1 }
    ]
  }'

# Expected if safe: server ignores unitPriceCents and looks up
#   WIDGET-4K's real price (4999) from the product catalog itself.
# Actual observed result: order total charged is $0.01 instead of $49.99,
#   confirmed via GET /api/orders/latest -> "totalCents": 1
```

**One-line note:** `/api/cart/checkout` must treat `unitPriceCents` as ignored input and look up every line-item price server-side from the product catalog by `sku`, exactly like the earlier `PRICES[plan]` fix — the server should never echo a client-supplied price back into a charge call.

These two exploits map onto named, recognized vulnerability classes — knowing the name helps you search prior art and CWE references when writing up a finding:

- **Mass assignment** — an API blindly binds the entire request body to a model, so a field never exposed in the UI (like `role` or `isAdmin`) rides along and gets written anyway. Fix: allowlist bindable fields per endpoint/caller, never blocklist.
- **Price/parameter tampering** — a client-supplied numeric field (price, quantity, discount, shipping cost) is trusted instead of recomputed from a server-side source of truth.
- **IDOR (Insecure Direct Object Reference)** — an ID in the URL or body (`/api/invoices/1042`) is trusted as proof of ownership; the client's UI only ever links to the current user's own IDs, but nothing stops a direct request with someone else's ID. Fix belongs in L05: check `record.ownerId === session.userId`, not just that the record exists.
- **Forced browsing** — a page or API route is "protected" only by not being linked from the UI (`/admin/export-all-users`), discoverable by guessing or reading the JS bundle's router config.
- **Hidden-field / disabled-field tampering** — HTML `hidden` or `disabled` input values (a price, a coupon flag, a `maxUses` counter) are trusted on submit because the UI never lets a user edit them, ignoring that "never lets a user edit them **through this form**" says nothing about a raw request.
- **Client-side-only rate/quota enforcement** — a "you've used 3/3 free exports today" counter kept in `localStorage` or component state, trivially reset by clearing storage or calling the API directly, when the real limit must be tracked and enforced server-side per authenticated user.

A note on where to run this: both exploit scripts above target `staging.example.com` deliberately. Run bypass exploits like this against an environment you own or have explicit authorization to test — staging, a local dev instance, or a sanctioned pentest/bug-bounty scope. The technique (raw HTTP client, no browser) is identical whether you're auditing your own app or someone else's, but the authorization to do it is not; running the same script against production you don't control, or a third party's app without permission, crosses from "security testing" into unauthorized access.

## Pitfalls

- **"But the button was disabled."** A disabled button is a DOM attribute, not a security control. Attackers don't click buttons; they read your JS bundle (unminified or not — `curl` doesn't run JS at all) and construct requests directly.
- **Confusing client-side validation with input sanitization.** Even bucket-1 UX checks (max length, format) still need a *server-side* re-check for a different reason: data integrity and downstream safety (SQL, XSS, buffer limits), not because the client is malicious but because the client might simply be wrong, stale, or a different client entirely (mobile app v1.2 that predates a new required field).
- **Hiding a feature in the UI and calling it "access control."** Feature-flagging a paid feature out of the nav bar for free users is fine for discoverability; it is not authorization. The API behind that feature must independently check entitlement on every call, because the flag never travels with the request in a way the server can verify.
- **Trusting client-computed derived values for anything with monetary or permission consequences** (totals, discounts, "isEligible" booleans, role claims embedded in a JWT payload that isn't signature-verified server-side). If the server didn't compute or independently verify it, treat it as attacker-controlled.
- **Validating only the "happy path" bypass and stopping.** Testing that `role: "admin"` gets rejected but not testing `role: "superadmin"` or `role: null` or an array `role: ["member","admin"]` (which some frameworks silently coerce). Mass-assignment bugs often hide in the fields you didn't think to hide from the UI at all — the fix should be an *allowlist* of settable fields, not a blocklist of the ones you thought to remove.
- **Fixing it by adding a second client-side check instead of a server-side one.** A common false-fix: "we added a confirmation dialog" or "we obfuscated the JS more." Neither changes what the server accepts. If the fix doesn't touch server code, it isn't a fix.
- **Assuming native mobile apps are harder to bypass than web, so the same rigor doesn't apply.** Certificate pinning and code obfuscation raise the bar for casual inspection but a determined attacker (or automated MITM proxy tooling) still sees and replays the raw API calls. The server-side rule is identical: never trust the client, regardless of which client.
- **Treating this as a one-time audit instead of a standing review gate.** New features reintroduce this bug constantly because it's easy to write "the frontend already validates this" in a PR description and have it sound reasonable. Bake the question — "what happens if this exact request arrives without the UI?" — into code review for any endpoint that changed.
- **Mistaking CORS for access control.** A restrictive `Access-Control-Allow-Origin` header stops *other websites' JavaScript* running in a victim's browser from reading your API's responses. It does nothing to a direct `curl` request, a Postman call, or a script — CORS is a browser-enforced convention between browsers and servers, not a check the server performs against the caller. Plenty of teams believe "we locked down CORS" means "we locked down the API." It means nothing of the kind.
- **Trusting client-supplied identity headers because "our reverse proxy sets that."** If a header like `X-User-Id` or `X-Internal-Role` is trusted by application code, verify it's stripped from any inbound request and *only* ever set by the proxy/gateway itself — otherwise a client can set it directly and skip the gateway's logic entirely (relevant again in L04, but the root cause is this lesson's mistake: trusting a value that originated, or could originate, from outside the trust boundary).

## Terms used

- **client-side-controls-are-ux-not-security** — Anything enforced in the browser or mobile app (validation, disabled buttons, hidden UI, computed values) is convenience for honest users, never a guarantee against a motivated one, because the client runs on hardware and inside a process the attacker fully controls.
- **trust-boundary** — The exact point where a request crosses from a zone you don't control (user's device, browser JS, mobile app) into a zone you do (your server process). Every value must be re-verified at this crossing regardless of what checks ran before it, because "before" happened somewhere you can't see or trust.

## Going deeper

- **[[../owasp-top-10/_index.md]]** — this lesson is essentially OWASP's Broken Access Control (A01) and mass-assignment/insecure design categories in miniature; the top-10 list gives the taxonomy of what "trusting the client" turns into in production.
- **[[../authorization/_index.md]]** — once you accept that the client can't be trusted to gate access, the real question becomes how the server correctly gates it; that's the authorization guide.
- **[[../web-auth/_index.md]]** — role claims embedded in tokens (JWTs, session cookies) are a frequent client-trust trap when signatures aren't re-verified server-side on every request.
- **[[../api-design/_index.md]]** and **[[../rest/_index.md]]** — the allowlist-of-settable-fields pattern (reject unknown/sensitive fields on PATCH) is fundamentally an API design discipline, not a security bolt-on.
- **[[../threat-modeling/_index.md]]** — the inventory-and-classify workflow in this lesson (list every client control, ask "what if this exact value arrives from an attacker") is a miniature, feature-scoped threat model; the full guide scales the same question to an entire system.
- Sibling lessons: [[./L01-one-control-one-breach.md]] sets up why any single layer — including "the client validated it" — collapsing shouldn't be catastrophic; [[./L04-the-api-boundary.md]] is where the server-side re-check formally lives; [[./L05-app-logic-doesnt-trust-frontdoor.md]] goes one layer deeper into business-rule enforcement inside the code path itself, beyond just the request boundary.
