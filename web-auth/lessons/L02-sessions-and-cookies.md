# Rung 2 — Sessions and Cookies: Keeping Someone Logged In

> **The oldest web-auth pattern is still one of the best**: a random opaque ID in a cookie, pointing at server-side state, gives you login persistence without ever putting secrets in the browser.

**Tier:** Beginner  ·  **Lesson handle:** A login route that creates a server-side session, sets a cookie with `HttpOnly`, `Secure`, and an explicit `SameSite` value, regenerates the session ID on login, plus a table mapping each cookie attribute to the problem it solves and the value you chose.

---

## Intuition

Picture a coat-check counter at a busy restaurant. You hand the attendant your coat, and she gives you a small numbered ticket — stub 4471. The stub means nothing to anyone else. It has no coat sewn into it. If someone pickpockets the ticket while you are at the table, all they have is a number; the real coat is still behind the counter, and the counter staff decide who gets it back.

That is exactly how a server-side session works.

When you log in, the server:
1. Verifies your credentials.
2. Creates a record in its own memory (or a database, or Redis) that says "this session belongs to user Alice, she has the `admin` role, she last acted at 14:32."
3. Generates a random stub — the **session ID** — and sends it to your browser in a cookie.

From that point on, every request your browser makes to the same site automatically includes the cookie (your ticket stub). The server looks up the stub in its session store, finds Alice's record, and knows who you are — without you re-entering your password.

The session ID is opaque: it is not your username, not your role, not your email. It is a random number that maps to those things only on the server. A thief who intercepts it gets a key — but only as long as the lock exists. When the server destroys the session record on logout, the key opens nothing.

Now add one more piece to the coat-check analogy: **the ticket lives in a pocket that your table companions cannot reach into**. That pocket is the `HttpOnly` flag on the cookie. JavaScript running in the page — including any malicious script injected by an attacker — cannot read an `HttpOnly` cookie. The ticket is yours; nobody at the table can copy it.

Carry this picture through the whole lesson. Every security attribute we add to the cookie is another physical constraint on how the ticket can be handled.

---

## What's actually happening

### Session creation: from credentials to cookie

The moment a user submits their login form and the server confirms their password (via a slow hash comparison — that is rung 1's job), the session lifecycle begins.

**Step 1 — Generate a session ID.** The server generates a long, random, unpredictable string. This string must come from a cryptographically secure random source — not `Math.random()`, not a sequential counter, not a timestamp. Most frameworks do this for you. The randomness matters because if an attacker can guess or enumerate session IDs, they can hijack sessions without ever stealing a cookie. A good session ID is at least 128 bits of entropy, encoded as a hex or URL-safe base64 string.

**Step 2 — Store session data server-side.** The server creates a record keyed by that session ID. The record holds whatever you need about the session: user ID, roles, CSRF token, creation time, last-active time. This record lives on the server — in process memory for the simplest setups, in Redis or a database for anything that runs on more than one server. The client never sees this record. The client only ever sees the key.

**Step 3 — Send the session ID in a `Set-Cookie` header.** The HTTP response includes a header like:

```
Set-Cookie: sessionid=a3f9b2c1...; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=86400
```

The browser reads this header, stores the cookie in its cookie jar, and from that moment on will attach `Cookie: sessionid=a3f9b2c1...` to every matching request automatically.

**Step 4 — Every subsequent request.** The browser sends the cookie. The server receives it, looks up the session ID in its store, retrieves the session record, and proceeds as the authenticated user. No credentials are re-sent. No user data is stored in the browser.

```mermaid
sequenceDiagram
    participant Browser
    participant Server
    participant Store as Session store

    Browser->>Server: POST /login (username, password)
    Server->>Server: Verify password (slow hash)
    Server->>Server: Generate random session ID
    Server->>Store: Create record {userId, roles, createdAt}
    Server-->>Browser: Set-Cookie sessionid=a3f9b2c1..., HttpOnly, Secure

    Browser->>Server: GET /dashboard (Cookie sessionid=a3f9b2c1...)
    Server->>Store: Look up session ID
    Store-->>Server: {userId, roles}
    Server-->>Browser: 200 OK (authenticated response)
```
*The cookie only ever carries a pointer, the record it points to never leaves the server.*

### The cookie holds a pointer, not a secret

This distinction is worth dwelling on. Compare two approaches:

- **Store the user's role in the cookie**: `role=admin`. The server reads it directly. An attacker who intercepts or forges the cookie can escalate their privileges by editing the value.
- **Store an opaque session ID in the cookie**: `sessionid=a3f9b2c1...`. The server looks up the role in its own store. An attacker who intercepts the session ID can impersonate the user — but only until the server invalidates the session. And they cannot forge a different role, because the role lives on the server.

The indirection is the security property. The cookie is a pointer into server state, not the state itself.

### Cookie attributes, one by one

This is the heart of the lesson. A cookie without the right attributes is like a coat-check ticket printed on wet paper — functional, but easy to destroy or steal.

#### `HttpOnly`

When this flag is set, the browser will not expose the cookie to JavaScript. `document.cookie` will not show it. `fetch()` from the page cannot read it. XSS attacks that inject JavaScript into your page cannot exfiltrate it.

Without `HttpOnly`, any JavaScript running in the page — including code injected by an attacker through a comment field, a third-party ad script, or a supply-chain compromise — can read `document.cookie` and send the session ID to an attacker's server. The user's session is then completely hijacked.

**Set it on every session cookie. Always. No exceptions.**

#### `Secure`

When this flag is set, the browser will only send the cookie over HTTPS. It will refuse to attach it to plain HTTP requests.

Without `Secure`, if a user visits your site over HTTP — even once, even accidentally — their session cookie travels over the wire in plaintext. Anyone on the same network (coffee shop Wi-Fi, corporate proxy, ISP) can read it. This is a passive network attack, requiring no JavaScript injection.

**Set it on every session cookie in production.** You can omit it in local HTTP development, but your deployment configuration must add it.

#### `SameSite`

This attribute controls whether the browser sends the cookie on requests that originate from a different site. It has three values:

- **`Strict`**: The cookie is never sent on cross-site requests, period. If the user is on `attacker.com` and that page makes a request to `yourapp.com`, no cookie is sent. This fully prevents CSRF but breaks one common user flow: if someone clicks a link from an external site to your app, the first request arrives without the session cookie, so the user appears logged out until they navigate again.

- **`Lax`** (the modern browser default for cookies without an explicit `SameSite`): The cookie is sent on cross-site requests that result from top-level navigation using a "safe" HTTP method (GET). So clicking a link from `attacker.com` to `yourapp.com` works fine. But cross-site POST, PUT, or DELETE requests — the ones an attacker would forge — do not carry the cookie. This is a good default for most web apps.

- **`None`**: The cookie is sent on all cross-site requests. Required for legitimate cross-site use cases like embedded iframes or third-party integrations. Must be combined with `Secure` or browsers will reject it.

**Always set `SameSite` explicitly.** Relying on browser defaults is a recipe for surprises when users are on older browsers or when behavior changes between browser versions. For a standard login session, `Lax` is almost always the right choice. Use `Strict` if your app has no legitimate cross-site navigation entry points and you want maximum CSRF protection. Use `None` only when you genuinely need cross-site cookie sharing and know what you are doing.

`SameSite` is not the only CSRF defense — rung 3 goes deeper into the full threat model — but it significantly raises the bar.

#### `Path`

This attribute scopes the cookie to a URL path prefix. The browser only sends the cookie on requests whose path starts with the specified value.

`Path=/` means the cookie applies to the entire domain. `Path=/app` means it only applies to requests under `/app`. This matters in multi-application setups where different paths are served by different backends. For a typical single-application login, `Path=/` is correct.

#### `Domain`

This attribute scopes the cookie to a domain and its subdomains. If you set `Domain=example.com`, the cookie is sent to `example.com`, `api.example.com`, `admin.example.com` — any subdomain.

If you omit `Domain`, the cookie applies only to the exact host that set it. This is the safer default.

**Do not set `Domain` to a value broader than necessary.** If your session cookie is scoped to all of `example.com` and a subdomain has an XSS vulnerability, that subdomain can read or steal session cookies for the main app. Scope cookies as narrowly as your architecture permits.

#### `Max-Age` and `Expires`

These attributes control cookie lifetime.

- **`Max-Age=N`**: The cookie expires N seconds from now. Preferred over `Expires` because it is relative to the current time and does not depend on the client clock being correct.
- **`Expires=<date>`**: The cookie expires at an absolute date/time. Slightly less reliable because it depends on the client's clock.
- **No lifetime attribute**: The cookie is a **session cookie** — it lives in the browser's memory and disappears when the browser is closed (or the browser session ends, per browser behavior). It is not persisted to disk.

A cookie with `Max-Age` or `Expires` is a **persistent cookie** — it is saved to disk and survives browser restarts. This is the "remember me" behavior.

Which to use? For sensitive applications (banking, health), session cookies with short server-side timeouts are safer. The cookie vanishes when the browser closes and the server kills idle sessions after minutes or hours. For lower-stakes apps where convenience matters, a persistent cookie with a longer `Max-Age` (days to weeks) combined with server-side session expiry is common. Always combine a persistent cookie with both an idle timeout and an absolute timeout on the server — more on that below.

### Session fixation: why you regenerate the session ID at login

Session fixation is an attack that is elegant in its simplicity. Here is how it works:

1. An attacker loads your login page before authenticating. The server (if poorly designed) creates an unauthenticated session and sets a cookie with a session ID.
2. The attacker tricks a victim into using that same session ID — perhaps by injecting it via a URL parameter or a subdomain XSS.
3. The victim logs in. The server upgrades the session from "anonymous" to "authenticated as Alice" — but keeps the same session ID.
4. The attacker, who knew the session ID before login, now has an authenticated session.

```mermaid
sequenceDiagram
    participant Attacker
    participant Victim
    participant Server
    participant Store as Session store

    Attacker->>Server: GET /login
    Server->>Store: Create unauthenticated session
    Server-->>Attacker: Set-Cookie sessionid=fixed123
    Attacker->>Victim: Trick victim into using sessionid=fixed123
    Victim->>Server: POST /login (credentials, Cookie sessionid=fixed123)
    Server->>Store: Upgrade fixed123 to "authenticated as Victim"
    Server-->>Victim: 302 /dashboard (same session ID kept)
    Attacker->>Server: GET /dashboard (Cookie sessionid=fixed123)
    Server->>Store: Look up fixed123
    Store-->>Server: {userId Victim, authenticated}
    Server-->>Attacker: 200 OK, now impersonating Victim
```
*The attacker never needs to steal a cookie, they just need the victim to log in under an ID they already know.*

The fix is simple and mandatory: **always generate a brand-new session ID at the moment of successful login (and at any privilege change, such as sudo/step-up auth).** Destroy the old session. Issue a new one. The attacker's prior knowledge of the session ID becomes worthless.

Most well-maintained frameworks do this automatically. Verify that yours does. If you are using a lower-level HTTP library, you must do it yourself.

### Idle timeout vs absolute timeout

Two independent clocks should govern every session.

**Idle timeout**: How long can the session go without activity before expiring? If the user closes their laptop and comes back four hours later, should they still be logged in? The answer depends on your risk appetite. Banking apps use 5–15 minutes. E-commerce might use 30–60 minutes. Social apps might use days. The server tracks the `last_active` timestamp in the session record and compares it on every request.

**Absolute timeout**: How long can a session live regardless of activity? Even if the user keeps clicking, should an eight-hour-old session still be valid? An absolute timeout forces re-authentication after a maximum window, which limits the damage from long-lived stolen sessions. Common values are 8–24 hours for most apps, shorter for high-security contexts.

Both timers live on the server, not in the cookie. A cookie with `Max-Age=86400` controls when the browser forgets the cookie. The server's session record expiry controls when the session actually stops working. These two must be coordinated — a cookie that outlives its session record is harmless (the server will just find nothing when it looks up the ID), but a session record that outlives its cookie is unreachable dead state.

```mermaid
stateDiagram-v2
    [*] --> Unauthenticated
    Unauthenticated --> Active: login (new session ID issued)
    Active --> Active: request within idle limit (lastActiveAt refreshed)
    Active --> Expired: idle timeout exceeded
    Active --> Expired: absolute timeout exceeded
    Active --> LoggedOut: logout (record deleted, cookie cleared)
    Expired --> [*]
    LoggedOut --> [*]
```
*A session is only ever in one of these states, and every path back to `[*]` means the server-side record is gone.*

### What logout actually means

Logout is not just "delete the cookie in the browser." That leaves the session record alive on the server — an attacker who copied the session ID can still use it until the server-side record expires naturally.

Real logout has two steps:
1. **Delete the cookie on the client**: Send a `Set-Cookie` header with the same name, `Max-Age=0` (or an expired `Expires` date), and the same `Path` and `Domain`. The browser will delete the cookie.
2. **Destroy the session record on the server**: Remove the entry from the session store. Any subsequent request bearing that session ID will find nothing and be treated as unauthenticated.

Step 2 is the one that actually provides security. Step 1 is convenience — it removes the cookie from the browser so it stops being sent, which prevents accidental reuse. But if an attacker has already copied the cookie, only step 2 stops them.

---

## The workflow (copy this)

Here is the complete lifecycle of a safe session login and logout, as numbered steps you can implement in any language or framework:

**On login (POST /login):**

1. Receive credentials (username + password) over HTTPS.
2. Look up the user record by username. If not found, return a generic error. Do not reveal whether the username or the password was wrong.
3. Verify the password against the stored hash using a slow hashing function (bcrypt, argon2, scrypt). Do not compare plain passwords.
4. On success: **generate a new session ID** using a cryptographically secure random source. This must be fresh — do not reuse any existing session ID.
5. Destroy any pre-existing session associated with this browser (if you issued an anonymous pre-session). This prevents fixation.
6. Create a session record in the session store: `{ userId, roles, createdAt: now(), lastActiveAt: now() }`.
7. Send the response with `Set-Cookie: <name>=<new-session-id>; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=<your-chosen-ttl>`.
8. Redirect to the authenticated area or return a success response.

**On every authenticated request:**

1. Read the session cookie from the request.
2. Look up the session ID in the session store.
3. If not found or expired: treat as unauthenticated (redirect to login or return 401).
4. Check idle timeout: if `now() - lastActiveAt > idleLimit`, destroy the session and treat as unauthenticated.
5. Check absolute timeout: if `now() - createdAt > absoluteLimit`, destroy the session and treat as unauthenticated.
6. Update `lastActiveAt = now()` in the session store.
7. Proceed with `session.userId` as the authenticated identity.

**On logout (POST /logout):**

1. Read the session cookie from the request.
2. Look up and **delete** the session record from the session store.
3. Send `Set-Cookie: <name>=; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=0` to delete the cookie in the browser.
4. Redirect to the logged-out page or return a success response.

**On privilege change (sudo, step-up, password change):**

1. Complete the privilege verification.
2. Read the current session data you want to preserve (user ID, etc.).
3. **Generate a new session ID.** Store the session data under the new ID. Delete the old session record.
4. Issue the new session cookie.

---

## Produce the artifact

### Cookie-attribute table

This table should live in your implementation notes or README. Fill in the "Chosen value" column for your specific application.

```
| Attribute       | Problem it addresses                                      | Recommended value (typical web app)     |
|-----------------|-----------------------------------------------------------|-----------------------------------------|
| HttpOnly        | Prevents JS from reading the cookie (XSS exfiltration)   | Always set                              |
| Secure          | Prevents cookie transmission over plain HTTP              | Always set in production                |
| SameSite        | Limits cross-site requests carrying the cookie (CSRF)    | Lax (or Strict for no cross-site nav)   |
| Path            | Scopes cookie to a URL prefix                             | / (whole app) or narrower if warranted  |
| Domain          | Scopes cookie to a domain (and subdomains if set)        | Omit (exact host only) unless needed    |
| Max-Age         | Cookie lifetime in browser; session cookie if absent     | Match server-side absolute timeout      |
| Name prefix     | Prevents subdomain override of cookie                    | Use __Host- prefix if single-host app   |
```

**Note on `__Host-` prefix**: If your application lives on a single host (not shared across subdomains), naming the cookie `__Host-session` instead of `session` causes browsers to enforce that the cookie has no `Domain` attribute, has `Path=/`, and has `Secure`. It is an extra mechanical lock. Framework support varies, so check before relying on it.

### Login route skeleton (language-agnostic pseudocode)

```
POST /login
  body: { username, password }

  user = db.findUserByUsername(username)
  if not user:
    return 400 "Invalid credentials"   # same message as wrong password

  ok = slowHashVerify(password, user.passwordHash)
  if not ok:
    return 400 "Invalid credentials"

  # Prevent session fixation: destroy any existing pre-auth session
  if request.cookies["sessionid"]:
    sessionStore.delete(request.cookies["sessionid"])

  # Issue a fresh session
  newId = cryptoSecureRandom(32 bytes, hex-encoded)
  sessionStore.set(newId, {
    userId:       user.id,
    roles:        user.roles,
    createdAt:    now(),
    lastActiveAt: now(),
  }, ttl = ABSOLUTE_TIMEOUT_SECONDS)

  response.setHeader("Set-Cookie",
    "sessionid=" + newId
    + "; HttpOnly"
    + "; Secure"
    + "; SameSite=Lax"
    + "; Path=/"
    + "; Max-Age=" + ABSOLUTE_TIMEOUT_SECONDS
  )
  return 302 /dashboard
```

### Session middleware skeleton

```
# Runs before every authenticated route handler

function requireAuth(request, response, next):
  id = request.cookies["sessionid"]
  if not id:
    return 401

  session = sessionStore.get(id)
  if not session:
    return 401

  if now() - session.lastActiveAt > IDLE_TIMEOUT_SECONDS:
    sessionStore.delete(id)
    return 401

  if now() - session.createdAt > ABSOLUTE_TIMEOUT_SECONDS:
    sessionStore.delete(id)
    return 401

  sessionStore.update(id, { lastActiveAt: now() })
  request.currentUser = { id: session.userId, roles: session.roles }
  next()
```

### Logout route skeleton

```
POST /logout
  id = request.cookies["sessionid"]
  if id:
    sessionStore.delete(id)    # server-side destruction first

  response.setHeader("Set-Cookie",
    "sessionid="
    + "; HttpOnly"
    + "; Secure"
    + "; SameSite=Lax"
    + "; Path=/"
    + "; Max-Age=0"            # tells browser to delete immediately
  )
  return 302 /login
```

---

## Pitfalls

**Pitfall 1: Forgetting `HttpOnly`**
The tell: opening DevTools, going to the Application → Cookies panel (or running `document.cookie` in the console), and seeing your session cookie listed in plain text — or seeing it show up in JavaScript's `document.cookie` output.
Fix: Add `HttpOnly` to your `Set-Cookie` header. Verify in DevTools that the cookie row has a checkmark in the `HttpOnly` column. Test by running `document.cookie` in the browser console after login — the session cookie must not appear.

**Pitfall 2: Missing `Secure` in production**
The tell: users on HTTP (even via a redirect) have their session cookies sent in plaintext. You might not notice until someone on a shared network reports a stolen session. Network captures (Wireshark on the same Wi-Fi) would show the `Cookie:` header.
Fix: Set `Secure` on all session cookies. Enforce HTTPS at the load balancer or web server level. Use HSTS (`Strict-Transport-Security`) to prevent browsers from ever making an HTTP request to your domain. In your local dev environment, you can use a self-signed cert or a tool like `mkcert` to work over HTTPS.

**Pitfall 3: Leaving `SameSite` to browser defaults**
The tell: your app works fine, but you have not thought about what happens when a user navigates to your app from an external link after clicking something in an email, a search result, or another site. In some older browsers, the default was `SameSite=None`, which sends the cookie on all cross-site requests and gives you no CSRF mitigation at all.
Fix: Always set `SameSite` explicitly. Start with `Lax`. Test that clicking external links to your app lands the user in their authenticated session (it should, since top-level navigation with GET is permitted under `Lax`). If your app has no cross-site navigation entry points at all, use `Strict`.

**Pitfall 4: Not regenerating the session ID at login**
The tell: after a successful login, `document.cookie` (or a network capture) shows the same session ID that existed before the user typed their credentials — possibly an ID that was set when the user first visited the page, before authentication.
Fix: On every successful login, generate a new session ID. Delete the old session record. Issue the new cookie. Most mature frameworks do this automatically with a call like `request.session.regenerate()` — find the equivalent in yours and call it before setting any post-login session data.

**Pitfall 5: Session store that doesn't actually invalidate on logout**
The tell: after clicking logout, if you manually restore the old cookie (using DevTools or a browser extension that saves cookies), you can make requests and the server still treats you as authenticated. The cookie was deleted from the browser, but the server-side record was never removed.
Fix: Your logout handler must call `sessionStore.delete(id)` (or equivalent) before or at the same time as clearing the cookie. Write a test: log in, copy the session cookie value, log out, manually re-inject the cookie, make an authenticated request — you must get a 401.

**Pitfall 6: Overly broad `Domain` attribute**
The tell: your session cookie is scoped to `Domain=example.com`. Your main app is at `app.example.com`, but there is also a legacy tool at `old.example.com` with poor security practices. If `old.example.com` has an XSS vulnerability, JavaScript there can read cookies that are scoped to `example.com`, including your session cookie from `app.example.com`.
Fix: Omit the `Domain` attribute unless you have a specific reason to share the cookie across subdomains. Without `Domain`, the cookie is scoped to the exact host that set it. If you genuinely need cross-subdomain sessions (e.g., sharing auth between `app.example.com` and `api.example.com`), scope `Domain=example.com` deliberately and ensure all subdomains are equally hardened.

---

## Terms used

- **Server-side session**: A record stored on the server (in memory, Redis, or a database) that holds state associated with a user's current authenticated interaction. The client holds only a pointer to this record, not the record itself.

- **Session ID**: A random, cryptographically unpredictable string that serves as the key into the server-side session store. It is meaningless outside of the server's lookup table.

- **Cookie**: A small piece of data the server sends to the browser via a `Set-Cookie` response header, which the browser stores and automatically re-sends on matching requests via a `Cookie` request header.

- **Set-Cookie**: The HTTP response header used by the server to create or update a cookie in the browser. Its value contains the cookie name=value pair plus any attributes (`HttpOnly`, `Secure`, `SameSite`, etc.).

- **HttpOnly**: A cookie attribute that tells the browser not to expose the cookie to JavaScript (e.g., via `document.cookie`). Protects against session hijacking via XSS.

- **Secure**: A cookie attribute that tells the browser to only send the cookie over encrypted HTTPS connections, never over plain HTTP.

- **SameSite**: A cookie attribute that controls whether the browser sends the cookie on cross-site requests. Values: `Strict` (never on cross-site), `Lax` (only on safe top-level navigation), `None` (always, requires `Secure`).

- **Path (cookie attribute)**: Scopes a cookie to requests whose URL path starts with the specified prefix. `Path=/` applies to the entire site.

- **Domain (cookie attribute)**: Scopes a cookie to a domain and all its subdomains. Omitting it scopes the cookie to the exact host that issued it.

- **Max-Age**: A cookie attribute that sets the cookie's lifetime in seconds from the time it is received. A value of `0` causes the browser to delete the cookie immediately.

- **Session fixation**: An attack where an attacker causes a victim to authenticate using a session ID the attacker already knows, allowing the attacker to take over the now-authenticated session. Defeated by generating a new session ID at login.

- **Persistent cookie**: A cookie with a `Max-Age` or `Expires` attribute, causing it to survive browser restarts by being saved to disk.

- **Session cookie (cookie lifetime sense)**: A cookie with no `Max-Age` or `Expires` attribute. It lives in browser memory and is discarded when the browser session ends (typically when the browser is closed).

- **Idle timeout**: A server-side policy that invalidates a session after a period of inactivity (no requests made). Measured from `lastActiveAt`.

- **Absolute timeout**: A server-side policy that invalidates a session after a maximum wall-clock duration regardless of activity. Measured from `createdAt`.

- **Login**: The process by which a user presents credentials, the server verifies them, and a new authenticated session is created.

- **Logout**: The process by which both the server-side session record is destroyed and the browser cookie is cleared, ending the authenticated session.

- **Opaque token**: A value (like a session ID) whose meaning is known only to the issuer. The holder of an opaque token cannot decode or inspect it — they can only present it.

- **Stateful**: A system that stores session state in a central location (the server or session store) and requires that location to be consulted on every request.

---

## Going deeper

**Read:**
- MDN Web Docs — [Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie): the authoritative reference for every attribute covered in this lesson, with browser compatibility notes and edge cases.
- MDN Web Docs — [SameSite cookies explained](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie#samesitesamesite-value): detailed breakdown of the three `SameSite` values with examples of which requests each one blocks.
- OWASP — [Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html): the comprehensive practitioner reference covering session ID entropy requirements, timeout guidance, and implementation patterns.

**Practice:**
- Implement the cookie-attribute table as a living doc for a real or toy project. For each attribute, write one sentence stating not just the value you chose but the threat it addresses.
- Build a minimal login/logout with a real session store (Express + `express-session` + Redis, or Django's built-in sessions, or Rails sessions). Verify each attribute in DevTools. Try to read the session cookie via `document.cookie` — confirm it is hidden.
- Write a test that simulates session fixation: set a cookie manually before login, then verify the post-login cookie has a different ID.

**Bridge to rung 3:**
You now know how to keep someone logged in safely. But you have introduced two attack surfaces that deserve their own reckoning. First: even though `HttpOnly` hides the cookie from JavaScript, a sufficiently severe XSS attack can still make authenticated requests on the user's behalf — the attacker does not need to read the cookie to abuse the session. Second: even though `SameSite=Lax` reduces CSRF exposure, it does not eliminate it entirely, and your app may have legitimate cross-site contexts that require `SameSite=None`. Rung 3 builds the explicit threat model: what exactly can XSS do (and can it do anything with `HttpOnly` cookies?), what exactly can CSRF do (and what stops it?), and why the storage choice — `HttpOnly` cookie vs `localStorage` — is a tradeoff between two different failure modes, not a free lunch.
