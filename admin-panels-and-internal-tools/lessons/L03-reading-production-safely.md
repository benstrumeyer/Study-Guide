# Reading Production Safely
> Looking at a customer's data should be a scoped, capped, logged act — not a search box pointed at your whole database.

**Tier:** 3/10 - Reading Production Safely | **Lesson handle:** `reading-production-safely`

## Intuition

Picture the support queue at 9am. A customer emailed saying their order is missing. The support rep opens the admin panel, types the customer's email into a search box, and gets a result: name, full shipping address, the last four orders, and — because nobody thought hard about the search box — their full credit card number sitting right there in plain text, their date of birth, and a support-notes field where a previous rep once pasted a screenshot of a chat log containing someone else's data by mistake.

None of that was necessary to answer "where's my order." The rep needed an order status. They got a dossier.

This is the default failure mode of internal data browsers: they're built by engineers who have full database access anyway, so the tool just... shows what's in the database. Nobody asks "does this specific screen need this specific field," because permission checks feel like someone else's problem — the front door (SSO, RBAC) already decided this person is "an admin," so surely they can see whatever admins see.

The rung above this one (Every Actor Has a Name) established *who* is looking. This rung is about *what* they're allowed to see once they're in, and how much of it, and at what cost to log. The core discipline: reading production data is not free. Every field revealed is a small privacy event, every unscoped search is a way to enumerate customers you have no reason to touch, and every "load everything" query is a potential breach with a UI. Good internal tools treat looking as an action with consequences, not a background capability.

## What's actually happening

Four separate guardrails work together here, and it's worth naming why each one is a *different* control rather than one big "be careful" rule.

**1. Masking by default.** Sensitive fields — full card numbers, SSNs, raw passwords/tokens, precise geolocation, sometimes even full addresses or phone numbers — render redacted (`•••• •••• •••• 4242`, `***-**-6789`) in every view by default. Masking happens in the read path, not just in the UI: if the API response itself contains the plaintext and the frontend merely styles it hidden, anyone with devtools or a network tab has full access. The mask has to be enforced server-side, at the point the data leaves the trust boundary, or it isn't a control — it's a suggestion.

**2. Scoped search.** The search box does not do `SELECT * WHERE anything LIKE '%query%'` against the whole customer table. It requires a lookup key that ties to a specific, legitimate reason to be looking — an order ID, a ticket number, an exact email or account ID a customer gave the rep on the phone. Free-text fuzzy search across a name field turns the admin panel into a directory of your entire customer base, and directories get walked. A rep (or a compromised rep account, or a scraper using a stolen session) can enumerate: search "a", get 500 partial-name matches, search "an", narrow it down, and slowly reconstruct the whole customer list. Scoping search to exact-match lookup keys kills that pattern at the root.

**3. Result capping.** Even a legitimate scoped query should return a bounded number of rows and a bounded number of fields — not "everything associated with this account, forever." A support rep looking up order status doesn't need the customer's entire five-year order history rendered on one screen; they need the current one plus maybe the last three. Capping limits blast radius: if a session gets hijacked or a rep goes rogue, the amount of data exposed per query is small, and the shape of "someone pulled way more than a cap allows" becomes a detectable anomaly rather than invisible in a sea of normal-sized queries.

**4. Object-level authorization on staff, not just role checks.** This is the one teams miss most often. Role-based access control answers "is this a support rep?" It does not answer "should *this* support rep see *this specific* customer's record?" If your support org is segmented — region-based queues, tier-based (SMB vs enterprise), or you have data-residency requirements (EU customer data only visible to EU-authorized staff) — then every read of an individual object needs a check that ties the actor's scope to the object's scope, not just the actor's role to the general concept of "customer data." A rep with the "support" role should not be able to pull up any of 10 million customer records just because the role exists; they should only be able to pull up the ones assigned to their queue, their region, or their active ticket. Skipping this check is the internal-tools version of an IDOR (insecure direct object reference) — except the "attacker" is a legitimate, authenticated staff member with a totally ordinary role, which is exactly why it's easy to miss in review.

**Full reveal is a deliberate, logged act.** Sometimes a rep genuinely needs the real card's last four to confirm a chargeback dispute, or needs the unmasked SSN to verify identity for a fraud case. That's fine — but it should never be the default render. It should require an explicit action ("Reveal full value"), which itself:
- requires a reason to be entered or selected (dropdown + free text, not a rubber-stamp checkbox),
- may require a second factor of confirmation for the most sensitive fields,
- writes its own audit event distinct from "viewed the record" — reveal is a stronger signal than view, and your audit trail (rung 5) should be able to answer "who has unmasked this customer's SSN, and when, and why" as its own query, not buried inside general page-view logs.

The asymmetry matters: masked view is cheap and common; full reveal is rare and expensive. If reveal is as easy as view, you've built a masking *feature*, not a masking *control* — because the mask is one click away from meaningless, and reps will learn to click it out of habit within a week.

```mermaid
flowchart TD
    A[Staff opens customer lookup] --> B{"Search input is a\nlookup key? (order id,\nticket id, exact email)"}
    B -- No, free-text name/partial --> R[Reject / require exact key]
    B -- Yes --> C{Object-level check:\nis this record in staff's\nscope/queue/region?}
    C -- No --> D[403 — logged as denied access attempt]
    C -- Yes --> E[Return capped result set,\nsensitive fields masked]
    E --> F{Staff clicks\n'Reveal full value'?}
    F -- No --> G[Session ends — masked view only,\nlogged as a view event]
    F -- Yes --> H[Require reason + optional\nsecond factor]
    H --> I[Unmask field,\nlogged as a distinct reveal event]
```
**Caption: masking, scoping, and capping narrow what a query can return before it runs; reveal is a separate, harder-gated action logged on its own.**

> **Common misconception:** "We mask fields in the UI, so we're covered." Masking that happens only in frontend rendering (CSS, a `type="password"`-style widget, a React component that hides a string it already received) protects against shoulder-surfing, not against actual exposure. The full value is already sitting in the browser's memory and in the network response — visible in devtools, cacheable by browser extensions, loggable by any client-side error tracker, retrievable by anyone who can read that response off the wire. Real masking truncates or redacts the value server-side, before it's serialized into the API response, and the plaintext is only produced on an explicit, separately-authorized reveal request.

## The workflow (copy this)

A concrete pattern for building (or auditing) a "read production data" screen in an admin panel:

1. **Define the lookup key(s) for this screen.** What is the one piece of information a legitimate user of this screen will actually have in hand — order ID, ticket number, exact account email, subscription ID? Search accepts only exact or near-exact matches on these keys. No open-ended free-text search across PII fields.

2. **Classify every field the screen could show** into: public-to-staff (order status, product name), masked-by-default (card last-four already masked at the payment layer, address, phone, DOB), and reveal-gated (SSN, full card PAN if you ever store it, raw auth tokens — ideally you don't store these at all, but if you must, they're reveal-gated).

3. **Add the object-level check.** Before returning the record, verify the actor's staff scope (team, region, tier, active-ticket assignment) against the record's scope. This is a real authorization check in code, not a UI-level "don't show the button unless."

4. **Cap the result.** Decide a maximum row count and a maximum lookback window per query, and enforce it server-side. Pick numbers that match what the workflow actually needs (e.g., "last 5 orders," not "all orders").

5. **Log the view.** Every successful lookup writes an audit event: actor, subject record, timestamp, the lookup key used. This is cheap and should happen even for masked, ordinary views — it's what lets you later answer "who looked at this customer's account" if that customer disputes something or files a complaint.

6. **Build reveal as a separate, harder path.** A distinct button/action, a required reason field, a distinct and more prominent audit event, and — for your most sensitive fields — a second-factor or supervisor-approval step if your risk tolerance calls for it.

7. **Test the boundary, not just the happy path.** Confirm: a staff member outside a record's scope gets denied (not just hidden from the UI — actually denied at the API). Confirm: fuzzy/partial search inputs are rejected or return nothing. Confirm: the capped field set really is capped when you inspect the raw response, not just the rendered page.

## Produce the artifact

Write a one-page **"Data Browsing Guardrails" spec** for one real (or realistic) admin screen in a system you know — a customer lookup, an order detail page, a user account screen. Include:

- **Lookup key(s):** the exact inputs the search accepts.
- **Field classification table:** every field on the screen, marked public-to-staff / masked-by-default / reveal-gated.
- **Object-level scope rule:** in one sentence, what ties an actor to the records they're allowed to open (e.g., "support rep can view a customer record only if the customer has an open ticket assigned to that rep's queue").
- **Cap:** the row/date-range limit this screen enforces.
- **Reveal flow:** what triggers full reveal, what it requires (reason / second factor), and what it logs.

This is the artifact a security reviewer would actually want to see before this screen ships — and it's short enough that "we didn't have time to think about it" isn't a real excuse.

## Pitfalls

- **Trusting role checks alone.** "They're a support rep, so they can see customer records" skips the object-level question of *which* customer records. This is the single most common gap in real admin panels — most teams get RBAC roughly right and never add the per-object scope check on top.
- **Masking only on the frontend.** If the raw value ships in the API payload and the UI just hides it, it isn't masked — it's obscured. Enforce redaction server-side.
- **Free-text search on PII fields.** Any search box that does partial/fuzzy matching on names, emails, or addresses is an enumeration tool waiting to be walked. Require exact lookup keys.
- **No cap, or a cap that's technically present but huge.** A "cap" of 10,000 rows isn't a cap, it's a formality. Size caps to the actual workflow.
- **Logging views inconsistently.** If only *some* lookups get logged (say, only ones that hit a "sensitive" flag someone manually set on certain accounts), the audit trail has silent gaps exactly where you'd need it.
- **Treating reveal as a toggle instead of an action.** If unmasking is a client-side show/hide with no server round-trip, no reason capture, and no distinct audit event, it isn't a control — it's a checkbox users learn to click reflexively.
- **Forgetting support tooling itself leaks through logs and screenshots.** Even with the tool built right, a rep pasting a full customer record into a shared Slack channel or a screen-recorded support call re-exposes everything you just spent effort masking. Guardrails in the tool don't eliminate the need for staff training and DLP elsewhere — they just close the biggest, cheapest hole.

## Terms used

- **PII (personally identifiable information):** data that can identify a specific individual — name, address, SSN, DOB, etc.
- **Masking / redaction:** showing a truncated or substituted version of a sensitive value (e.g., last four digits) instead of the full value.
- **Object-level authorization:** a check that verifies an actor's permission against a *specific record*, not just their general role. Missing this is the internal-tools analog of an IDOR vulnerability.
- **IDOR (insecure direct object reference):** a vulnerability class where an authenticated actor can access an object they shouldn't just by knowing or guessing its ID, because the system checks "are you logged in" but not "is this yours to see."
- **Lookup key:** a specific identifier (order ID, ticket number, exact email) a search is scoped to require, as opposed to free-text matching.
- **Result capping:** enforcing a maximum number of records or fields returned by a query, regardless of how many technically match.
- **Reveal:** the deliberate, explicitly-triggered act of unmasking a redacted field, distinct from ordinary (masked) viewing.
- **Blast radius:** how much damage a single compromised credential, session, or bad actor can do given the access and data exposure available to them.

## Going deeper

- Compare how your payment processor or PCI-scoped systems handle card data masking (last-four only, tokenization, no raw PAN storage) — this is a mature, externally-audited version of the same masking-by-default principle applied to the single most regulated PII field most companies touch.
- Look at how your own product's *customer-facing* search already scopes queries (a logged-in user can only search their own data) — the admin panel needs the equivalent discipline, just scoped to "this staff member's assigned queue" instead of "this customer's own account."
- If your company is subject to data-residency rules (GDPR, and similar regimes elsewhere), object-level scope checks aren't just good practice — they may be the actual legal control that keeps EU customer data away from staff outside an authorized region.

## Check yourself

<details><summary>Answers</summary>

1. **Why is masking only in the frontend not real masking?**
   Because the unmasked value is still present in the API response and browser memory — visible via devtools, network inspection, extensions, or client-side logging — even though the UI hides it visually. Real masking redacts server-side before the value is serialized into the response.

2. **What's the difference between role-based access control and object-level authorization, and why does an admin panel need both?**
   RBAC answers "does this actor's role generally permit this kind of action" (e.g., "support reps can view customer records"). Object-level authorization answers "does this specific actor have permission for this specific record" (e.g., "is this customer in this rep's assigned queue/region"). A panel with only RBAC lets any rep pull up any customer, which is the internal-tools version of an IDOR.

3. **Why should search be restricted to exact lookup keys instead of free-text/fuzzy matching on names or emails?**
   Free-text search across PII fields turns the tool into an enumeration mechanism — an actor can incrementally query partial strings to reconstruct the customer list or profile individuals they have no legitimate reason to look up. Exact lookup keys (order ID, ticket number, precise email) require the searcher to already have a specific, legitimate reference point.

4. **Why should "reveal full value" be a separate action from normal viewing, with its own audit log entry?**
   Because view and reveal carry very different risk: masked view is common and low-risk, full reveal exposes the sensitive raw value and should be rare, deliberate, and reasoned. If reveal is as frictionless as view, staff will click it habitually, defeating the purpose of masking. A distinct, harder-gated action with its own audit trail keeps reveal traceable and intentional.

5. **Give an example of a "cap" that exists on paper but doesn't actually function as a guardrail.**
   A row limit set so high (e.g., 10,000 records) that it never meaningfully constrains what any real workflow would need — it technically satisfies "there's a cap" while providing no real blast-radius reduction.

</details>

## TL;DR

- Reading production data in an admin panel should be scoped, capped, and logged by default — never an unrestricted window into the whole database.
- **Mask sensitive fields by default**, and enforce the mask server-side — frontend-only hiding isn't real masking.
- **Scope search to exact lookup keys** (order ID, ticket number, exact email) — free-text/fuzzy search on PII enables enumeration.
- **Cap results** (row count, date range) to the minimum the workflow actually needs.
- **Add object-level authorization**, not just role checks — verify the actor's scope against the specific record, or you have the internal-tools version of an IDOR.
- **Log every view**, not just reveals — you need to be able to answer "who looked at this record" later.
- **Make full reveal a separate, harder-gated action**: explicit trigger, required reason, its own audit event, second factor for the most sensitive fields.
- The asymmetry is the point: ordinary masked viewing should be easy and common; unmasking should be rare, deliberate, and expensive.
