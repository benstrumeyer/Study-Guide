# Lesson 2 — The Attacker's Mindset: Trust Boundaries and Never Trusting the Client

> **The attacker does not use your UI**: Every enforcement that lives only in the browser is advisory decoration; the server is the only court of final appeal.

**Tier:** Beginner  ·  **Lesson handle:** A trust-boundary table for one feature marking every input crossing, what is currently trusted, what the server must re-verify, and at least one client-side check an attacker could skip.

---

## Intuition

Picture a concert venue. The front door has a bouncer with a stamp and a guest list. Get your wristband and you are in. The security team's logic is: *if someone is inside, they already passed the bouncer*. So backstage, the greenroom corridor, the equipment cage — all of it is left unguarded. Anyone with a wristband wanders wherever they like. That is fine as long as every single person in the building entered through the front door.

But there is a loading dock around the side. It is unlocked because the roadies need it. An attacker does not fight the bouncer. The attacker walks around the building, finds the loading dock, and is now inside — with the same implicit trust as every properly stamped guest, because the backstage crew is not checking wristbands, only checking whether you are already inside.

That loading dock is your API endpoint. The bouncer is your JavaScript validation. The wristband check is the disabled form field or the greyed-out button that says "you cannot submit more than 100 items." The backstage crew assuming everyone inside is safe is your server accepting whatever the browser sends.

The attacker never touches your front door. They open a terminal, craft a raw HTTP request with whatever values they choose, and POST it directly to your server. Every piece of logic you put in the browser — input length limits, dropdown option restrictions, checkbox disabled states, price calculations, discount eligibility, quantity ceilings — is simply absent from that request. The server receives the bytes and, if it does not independently re-verify them, acts on them faithfully.

This is the first and most important mental shift in security: **your application has two audiences**. Normal users interact through the interface you designed. Attackers interact through the protocol your server speaks. The interface is irrelevant to the attacker. The protocol is everything.

---

## What's Actually Happening

### The attacker controls the entire request, byte by byte

When a browser sends an HTTP request, every part of that request is data the user's machine produced. The URL, the query string, every header, every cookie, every form field, every byte of the request body — all of it travels over a network from a machine the user controls, through infrastructure neither you nor they fully owns, to your server. The attacker is not some outside force trying to break in; the attacker *is* the client. They can construct any request they want.

This is not a theoretical threat requiring special tools. Anyone with browser developer tools can:

- Open the Network tab, find a request, right-click, and copy it as a `curl` command.
- Edit that command: change a price, an item ID, a quantity, an account number, a role flag, a coupon code.
- Paste the modified command into a terminal and execute it.

No exploit kit. No hacking expertise. Just copy, edit, paste. If your server trusts the values from that request without independent verification, the attacker has just done whatever the modified values authorized.

```mermaid
sequenceDiagram
    participant U as Browser (attacker's machine)
    participant JS as Client-side JS
    participant S as Server

    U->>JS: Load page, trigger action
    JS->>JS: Enforce maxlength, disabled button, dropdown limits
    JS->>S: POST request, values already checked
    Note over U,S: Normal user path, JS runs first

    U->>S: POST request, crafted directly with curl
    Note over U,S: Attacker skips the browser entirely
    S-->>U: 200 OK, if server trusts the values
```

*The JavaScript checks never run for a request the attacker builds by hand.*

### Client-side checks serve UX, not security

JavaScript validation is genuinely valuable. It catches a mistyped email address before a round-trip to the server. It prevents a form submission that is obviously wrong. It tells the user immediately that a required field is blank. These are real user-experience wins.

But the moment you treat a JavaScript check as a *security* enforcement, you have made a category error. The JavaScript runs on the attacker's machine. They can disable it, route around it, or simply not use the browser at all. A `maxlength` attribute on an input field tells the browser's DOM to reject long strings; it does nothing to constrain what the server receives. A `disabled` attribute on a button tells the browser's rendering engine not to let the user click it; it does nothing to block a direct POST request.

The rule is categorical: **client-side validation is UX; server-side validation is security**. Both matter, but they serve different masters.

### Trust boundaries: where the seam lives

A trust boundary is the line between territory you control and territory you do not. Data on one side of that line is yours — produced by your code on your server, stored by your system, retrieved by your system. Data on the other side is theirs — produced by a user's browser, a third-party webhook, an external API, a file upload, a URL parameter.

Every time data crosses from their territory into yours — from untrusted to trusted — that crossing is a trust boundary. And every crossing needs a control: some server-side check that decides whether to accept the data, reject it, or transform it into something safe.

The concrete crossings in a typical web feature include:

- Query string parameters reaching a database query
- Form body fields used to construct a record
- Cookie values used to establish session identity
- File upload contents written to disk or parsed
- Webhook payloads used to trigger business logic
- URL parameters used to identify which resource to act on
- HTTP headers used to determine client behavior or identity

The attacker's game is to find a crossing with a weak or missing control and push something through that the application was not designed to receive.

### Authentication and authorization are not the same thing — ever

This conflation causes more real-world access-control bugs than almost anything else, so it deserves its own section.

**Authentication** is the question: *who are you?* It is the act of establishing identity. Logging in with a password, presenting a session token, submitting an API key — these are authentication events. When authentication succeeds, the server knows something about who is making the request.

**Authorization** is the question: *what are you allowed to do?* Given that we know who this person is, may they perform this specific action on this specific resource? These are separate questions. A valid session token tells you who someone is. It says nothing at all about whether they are allowed to read *this* document, delete *that* order, or access *that* account record.

The classic bug: a developer builds a feature, adds a login check — good, only authenticated users get this far — and then stops. They confirm "user is logged in" but never confirm "user is allowed to act on this specific thing." The result is that any authenticated user can request any other user's data simply by changing an ID in the URL. This is called an Insecure Direct Object Reference (IDOR) and it is pervasive precisely because the developer did the authentication check correctly and thought they were done.

Authentication and authorization must always be checked independently, at every action, by the server, for the specific resource being accessed.

```mermaid
sequenceDiagram
    participant A as User A
    participant S as Server

    A->>S: GET /order/A123, session token for A
    S->>S: Check session valid? Yes
    S-->>A: Return order A123

    A->>S: GET /order/B456, session token for A
    S->>S: Check session valid? Yes
    Note over S: No check that order.user_id equals session.user_id
    S-->>A: Return order B456, belongs to another user
```

*The server confirmed who was asking but never confirmed they were allowed to see this specific order.*

### Trust is graded, not binary

It is tempting to think of the world as "trusted" versus "untrusted" and be done with it. Reality is more nuanced, and the nuance matters when you are designing controls.

Consider the spectrum:

**Anonymous** — the request carries no identity. The server knows nothing about who is asking. Controls must assume the worst: this could be anyone, including an active attacker probing the system.

**Authenticated** — the request carries a valid session credential. The server knows who is asking. This is a meaningful step up in trust for many purposes, but it does not authorize anything specific. A logged-in user is still a stranger to every resource they have not been explicitly granted access to.

**Authorized for this object** — the server has confirmed that this specific principal may perform this specific action on this specific resource. Only here does the trust level justify proceeding with the operation.

**Privileged** — the principal carries elevated roles (admin, support agent, internal service). Even here, actions should be scoped and logged; privilege is not a blanket authorization to do anything.

The mistake is collapsing multiple rungs into one. "They're logged in so they can access it" skips from authenticated to authorized-for-this-object without doing the work of the middle step. Your controls need to match the right rung, not the nearest approximation.

```mermaid
flowchart TD
    A["Anonymous<br/>(no identity)"] --> B["Authenticated<br/>(valid session)"]
    B --> C["Authorized for this object<br/>(confirmed permission on this resource)"]
    C --> D["Privileged<br/>(elevated role, still scoped and logged)"]
    B -.->|"Mistake: skip straight to acting"| X["Acts without object-level check"]
```

*Each rung needs its own check; jumping from authenticated straight to acting is the classic IDOR mistake.*

### The 'view source / open the API directly' move

Here is a practical exercise that re-frames your thinking instantly. Open one of your own features. Right-click the page and choose "View Page Source." Look at every hidden input field, every data attribute, every embedded JSON object. Those are values the attacker can read. If any of them carry information that the server later trusts — a price, a discount amount, a user role, a permission flag, an item ID — you have a candidate for tampering.

Now open the browser's Network tab. Trigger the action you care about. Find the outbound request. Look at what it sends: URL parameters, request body, headers. Ask yourself: if I changed this value to anything I wanted, what would the server do with it? If the answer is "act on it" rather than "reject it or re-derive it server-side," you have found a trust boundary without a control.

This is not a sophisticated attack. It is the first thing an attacker does. It takes about two minutes. The bugs it finds are not edge cases; they are architectural misassumptions baked into the feature from day one.

### HTTPS does not make the contents trustworthy

This misunderstanding is common enough to call out explicitly. HTTPS encrypts the channel between the client and the server. It protects the data in transit from being read or modified by someone in the middle of the network — a coffee-shop eavesdropper, an ISP, an intermediary proxy.

HTTPS says nothing whatsoever about whether the data itself is honest or safe. The attacker does not need to intercept the request; they are the one sending it. HTTPS just means their tampered request is encrypted on its way to you. It arrives at your server in perfect, unmodified, authenticated-channel condition — carrying exactly the malicious values they crafted.

Encrypted does not mean trustworthy. Trustworthy means the server independently verified the values are acceptable.

---

## The Workflow (copy this)

Use this workflow whenever you are building a new feature or reviewing an existing one. It takes ten to twenty minutes and prevents an entire category of bugs.

**Step 1 — List every input crossing.**
For the feature you are examining, write down every place where data produced outside your server enters your server-side code. Include: query string parameters, route parameters, request body fields, headers the server reads, cookies, file upload contents, webhook payloads, and anything the server fetches from a URL the user supplied. Do not skip the ones that seem harmless.

**Step 2 — For each crossing, name what data is crossing.**
Be specific. Not "the form fields" but "the quantity (integer), the product ID (string), the coupon code (string), the shipping address (object with five sub-fields)." Name them one by one. Vagueness here is where controls get missed.

**Step 3 — For each piece of data, ask: what does the server currently trust this to be?**
Does the server assume the product ID belongs to the current user without checking? Does it assume the price field was set by the server rather than the client? Does it assume the quantity is within a valid range because the UI prevents otherwise? Write down the assumption explicitly, even if it feels obvious.

**Step 4 — For each piece of data, ask: what does the server independently re-verify?**
Re-verification means the server checks, using its own data and logic, that the claimed value is acceptable. Checking that a product ID exists in the database is not sufficient; checking that it exists *and belongs to the requesting user* is. For each input, write down what is actually verified — not what you intend to verify, but what the current code demonstrably does.

**Step 5 — Identify checks that exist only on the client side.**
For each input, ask: is there validation in JavaScript, a disabled HTML attribute, a maxlength, a dropdown that only shows certain options, or a hidden field that the UI never lets the user edit? These are client-only checks. List them. Each one is a control that an attacker bypasses by not using the browser.

**Step 6 — For each client-only check, ask: what happens if this check is absent?**
If the quantity ceiling enforced in JavaScript is ignored and the attacker sends 10,000 instead of 10, what does the server do? If the price is in a hidden field and the attacker sets it to 0.01, does the server recalculate or trust it? Write down the impact. This is your risk inventory.

---

## Produce the Artifact

Copy this table and fill it in for one feature. One feature means one user-facing action: "add item to cart," "submit support ticket," "update account email," "apply coupon code." Do not try to cover your whole application at once — one feature done thoroughly is the habit.

```
TRUST BOUNDARY TABLE
Feature: [Name the specific user action]
Date: [Today's date]

| # | CROSSING               | DATA CROSSING                        | CURRENTLY TRUSTED (what the server assumes) | MUST RE-VERIFY SERVER-SIDE (what should be checked) | CLIENT-ONLY CHECK? |
|---|------------------------|--------------------------------------|---------------------------------------------|------------------------------------------------------|--------------------|
| 1 | POST /cart/add         | product_id (string from form body)   | Belongs to the current user's allowed items | Product exists AND user is allowed to purchase it    | No — but missing   |
| 2 | POST /cart/add         | quantity (integer from form body)    | Between 1 and 10 per UI restriction         | Server must enforce max quantity independently        | Yes — JS maxval    |
| 3 | POST /cart/add         | price (hidden field from form body)  | Correct price for the product               | Server must look up price from DB, never trust client | Yes — hidden field |
| 4 | GET /order/:id         | id (route parameter)                 | Belongs to the requesting user              | SELECT and confirm order.user_id = session.user_id   | No — missing check |
| 5 | Cookie: session_token  | Session token                        | Valid and unexpired                         | Verify signature + expiry server-side on every req   | No — done          |
```

**Instructions:**
- Row per crossing, not per endpoint. One endpoint with five inputs gets five rows.
- "Currently trusted" is what the code *does*, not what it *should* do. Be honest.
- "Must re-verify server-side" is what needs to happen on the server, independent of any client behavior.
- "Client-only check?" is Yes if a browser attribute, JS function, or UI element is the only thing enforcing a constraint.
- A row where "Currently trusted" exceeds "Must re-verify server-side" is a gap. Each gap is a finding.

When you finish, count the rows where "Client-only check?" is Yes. Those are the rows where an attacker with a terminal has no constraint at all. Prioritize fixing those first by moving the enforcement to the server.

---

## Pitfalls

**Pitfall 1: Trusting hidden form fields**
The tell: A form contains `<input type="hidden" name="price" value="29.99">` and the server reads `request.body.price` to charge the user. The field is invisible in the UI and never shown to the user, so it feels safe — surely they cannot change it. But any hidden field is in the HTML source; the attacker reads it in two seconds and replaces it with whatever they want.
Fix: Never trust any value from the client that represents server-authoritative data. Prices, discount amounts, account balances, user roles, internal IDs — look these up from your database using the session's verified identity. If you need a price for a product, look it up by product ID. Do not accept it from the form.

**Pitfall 2: Relying on JavaScript validation as a security control**
The tell: The server code has no validation of a field's range, length, or format because "we validate that in the frontend." Code reviews sometimes accept this as sufficient. It is not. The JS never runs when the attacker sends a raw request.
Fix: Every security-relevant constraint — maximum value, allowed characters, required format, range limit — must be enforced in server-side code. The client-side check can remain for UX, but it cannot be the only check.

**Pitfall 3: "They'd have to guess it" as a security control**
The tell: An internal ID like a database auto-increment integer is used as the only control for accessing a resource. The reasoning is that users will not guess other IDs. This is obscurity, not security. Integers are sequential and trivially enumerable. UUIDs are harder to guess but still not a proper authorization check — if the server acts on any valid UUID without confirming the requester owns it, an attacker who learns one UUID (from a shared link, a log, an error message) now has access.
Fix: Guessing difficulty is not an authorization control. The server must confirm ownership or permission on every request, regardless of how obscure the identifier seems.

**Pitfall 4: Conflating authentication with authorization**
The tell: The access control check reads `if (!req.session.userId) return 403` and then proceeds to act on whatever resource was requested without confirming the user may access that specific resource. The comment says "we check auth here." The check is confirming authentication (is there a logged-in user?) but not authorization (may this user access this resource?).
Fix: Authentication and authorization are two separate checks, always. After confirming a valid session exists, perform a second check: does this session's principal have permission for this action on this object? The query must join on the user's identity: `SELECT * FROM orders WHERE id = ? AND user_id = ?` rather than `SELECT * FROM orders WHERE id = ?`.

**Pitfall 5: Assuming HTTPS makes request contents trustworthy**
The tell: A security decision — "is this value safe to use?" — is made partly on the basis that "the connection is encrypted." The encryption of the channel has no bearing on the integrity of the content. The attacker is the one who sent the content; they already know what it says and they chose those values deliberately.
Fix: Treat HTTPS as what it is: protection against network-level interception. It is a necessary baseline for any production application. It does not substitute for any server-side validation of the data inside the request.

**Pitfall 6: Auditing the UI instead of the API**
The tell: A security review walks through the application's pages and forms, confirms that dangerous inputs are not visible or editable in the UI, and concludes the feature is safe. The API endpoints are never tested directly.
Fix: Security reviews must target the protocol, not the interface. Test the API endpoints directly with crafted requests — using curl, a browser's Network tab with "copy as curl," or any HTTP client. The UI is irrelevant. The question is: what happens when the server receives this value, regardless of whether the UI would ever send it?

---

## Terms Used

- **Trust boundary** — The seam where data or control crosses from untrusted (user-controlled) to trusted (server-controlled). Every crossing requires a server-side control that independently validates the data.

- **Authentication** — Verifying who a principal is; proving identity. A valid session token is an authentication artifact. Authentication alone does not authorize any specific action.

- **Authorization** — Determining what an authenticated principal is permitted to do or access. The question "may this identity perform this action on this resource?" must be answered independently of authentication, for every action, on the server.

- **Principal** — The authenticated identity on whose behalf a request is made; the "who" that authorization decisions are evaluated against.

- **Client-side validation** — Checks performed in the browser: JavaScript logic, HTML attributes like `maxlength` and `disabled`, dropdown option sets, hidden fields. Advisory only; the attacker controls the request and can omit all of them.

- **Server-side validation** — Authoritative re-verification of everything that matters, performed by server code using server-owned data. The only court of final appeal. Cannot be bypassed by the attacker without compromising the server itself.

- **Request tampering** — Modifying the content of an HTTP request (parameters, body, headers, cookies) before or during transmission to cause the server to perform unintended actions.

- **Untrusted input** — Any data the server did not produce itself: query strings, form bodies, headers, cookies, uploaded files, webhook payloads, URL parameters, and data fetched from user-supplied URLs.

- **Threat model (intro)** — A structured analysis of a feature's trust boundaries and the controls that must guard each one. At this rung, threat modeling means systematically asking "who could send what to this crossing, and what would happen?" — the trust boundary table is a lightweight threat model.

---

## Going Deeper

**Read:**
For a deeper introduction to the attacker's mindset applied to systems, look into introductory threat modeling resources — specifically the STRIDE mnemonic (Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege). The "Tampering" category maps directly to what this lesson covers. OWASP's Cheat Sheet Series has a Threat Modeling Cheat Sheet that expands on trust boundary diagramming.

**Practice:**
Pick any feature you have built or worked on in the past month. Open it in the browser. Open the developer tools Network tab. Trigger the feature's primary action and find the outbound request. Copy it as curl. Now modify one value — a product ID, a quantity, a price, an account number — to something you would not expect a normal user to send. Run the modified request. What does the server do? This fifteen-minute exercise almost always finds something worth fixing. Do it for every trust boundary table you produce.

**Practice (deeper):**
Take a form with any kind of validation — a quantity limit, a character restriction, a dropdown with fixed options — and send a POST request directly to the form's action URL with values outside those constraints. You do not need special tools: the browser's developer console can do this with a `fetch()` call. Note what the server returns. If it processes the out-of-bounds values, you have just demonstrated a client-only check with no server enforcement.

**Bridge to Rung 3:**
The attacker's mindset and trust boundary thinking are the lens. Rung 3 applies that lens to the first concrete vulnerability class: injection. Injection is precisely what happens when untrusted data crosses a trust boundary into an interpreter — SQL, shell, template engine — and the server fails to keep data and code structurally separate. Every injection bug is a trust boundary violation: data from the untrusted side was allowed to change the meaning of commands on the trusted side. The mindset you have built in this lesson is exactly what you need to recognize and fix it.
