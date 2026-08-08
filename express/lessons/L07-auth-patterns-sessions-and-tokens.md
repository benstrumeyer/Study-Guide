# Auth Patterns: Sessions and Tokens
> **Middleware that proves identity**: Authentication establishes who you are; authorization decides what you may do — and they are two distinct middleware concerns wired in sequence.

**Tier:** Advanced  ·  **Lesson handle:** Build an auth middleware that verifies a credential (session or token), attaches the identity to `req.user`, rejects unauthenticated requests with a 401, and gates one route so only an authorized role can reach it (403 otherwise).

---

## Intuition

Imagine a concert venue. At the front gate, a security guard checks your ticket and stamps your wrist. That stamp is authentication — it proves you paid and belong inside. Once you're in, a second guard at the VIP lounge door checks your wrist for a *different* color stamp before letting you past. That's authorization — knowing who you are is necessary but not sufficient; you also need the right level of access.

In Express, the front-gate guard is your **auth middleware**: it reads some credential from the request (a cookie, a header, a token), validates it, and if it checks out, writes a `req.user` object that every downstream handler can trust. The VIP-lounge guard is a separate, lighter **role check middleware** that simply reads `req.user.role` and either calls `next()` or sends a 403.

The key insight is that neither guard knows anything about the specific route they protect. They are reusable, composable pieces. A route just stacks them:

```
router.get('/admin/dashboard', authenticate, requireRole('admin'), handler)
```

Read that left to right: prove identity first, check role second, do real work third. If step one fails, step two and three never run. This is the entire mental model of auth in Express.

The two dominant patterns for *how* you prove identity are **sessions** and **tokens**. They answer the same question — "who is this person?" — but store the answer in completely different places, with very different tradeoffs around revocation, horizontal scaling, and attack surface. Understanding why each exists, and what it sacrifices, is what this lesson is really about.

---

## What's Actually Happening

### Authentication vs. Authorization: Not the Same Thing

These two words are often used interchangeably in casual conversation, and that sloppiness causes real bugs. Keep them separate:

- **Authentication (AuthN):** Verifying identity. "Are you who you claim to be?" The output is `req.user` — a trusted object that says *who* is making this request.
- **Authorization (AuthZ):** Verifying permission. "Are you allowed to do this?" The input is `req.user`; the output is either `next()` or a `403 Forbidden`.

Authentication always runs first. You cannot authorize a request until you know who made it. In Express, this sequencing is enforced simply by the order you add middleware to a route.

### The Two Patterns

#### Pattern 1: Server-Side Sessions

In session-based auth, the server owns the truth. Here is the flow:

1. The client POSTs credentials (username + password) to a login endpoint.
2. The server validates the credentials, creates a session record in a store (memory, Redis, a database), and hands the client back a **session ID** — a random, opaque string — in a `Set-Cookie` header.
3. On every subsequent request, the browser automatically sends that cookie back.
4. The auth middleware reads the session ID from the cookie, looks it up in the store, retrieves the associated user record, and writes it to `req.user`.

The credential that travels over the wire is the session ID, which means nothing to an attacker by itself — the real user data lives server-side. This makes **revocation trivial**: delete the session record from the store and the session ID becomes worthless immediately, regardless of how long it was originally issued for. Log someone out from all devices at once? Delete all their sessions. Compromised account? Purge everything.

The costs are real, though. Every authenticated request requires a store lookup. In a horizontally scaled system with multiple server instances, all instances must share the same session store — you cannot simply keep sessions in the server's local memory. You need Redis or a similar shared service, which is another thing to operate. And because the session ID travels in a cookie, the classic CSRF attack surface applies: a malicious site can trick a victim's browser into making credentialed requests. You defend this with the `SameSite` cookie attribute and explicit CSRF tokens (more on this in Pitfalls).

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant Store as Session Store

    Client->>Server: POST /login (username, password)
    Server->>Server: verify credentials
    Server->>Store: create session record
    Server->>Client: Set-Cookie sessionId=abc123

    Client->>Server: GET /profile (Cookie sessionId=abc123)
    Server->>Store: look up sessionId
    Store->>Server: session data (user)
    Server->>Server: req.user = session.user
    Server->>Client: 200 profile data
```
*The server is the source of truth — revoking access means deleting the store record.*

The `express-session` package handles the session store abstraction. You configure it once as application-level middleware and it takes care of reading, writing, and signing the session cookie automatically.

#### Pattern 2: Stateless Tokens (JWT)

In token-based auth, the client owns the truth. Here is the flow:

1. The client POSTs credentials to a login endpoint.
2. The server validates the credentials and issues a signed **token** — typically a JSON Web Token (JWT) — that encodes the user's identity and claims directly inside it (e.g., `{ sub: 'user_123', role: 'admin', exp: 1718000000 }`). The token is signed with a secret or private key so the server can verify it was not tampered with.
3. The client stores this token (in memory, `localStorage`, or a cookie) and sends it on every request, conventionally in the `Authorization: Bearer <token>` header.
4. The auth middleware verifies the token's signature, checks the expiry claim, and if valid, decodes the payload and writes it to `req.user`. No database lookup required.

The killer feature here is **statelessness**: the server holds no session state. Any server instance in a cluster can validate any token independently, because validation is pure cryptography — it only needs the secret key. This makes horizontal scaling trivially easy.

The cost that trips up many teams is **revocation**. A JWT is valid until its `exp` claim passes. If you need to invalidate a token before it expires — the user changes their password, the account is suspended, an admin revokes a session — you have no clean mechanism. The token is valid, and every server will accept it, because "invalid" is not a concept in a stateless system. The workarounds (a token blocklist in Redis, short expiry times plus refresh tokens) introduce exactly the kind of server-side state you were trying to avoid. Teams that need instant revocation often end up with the worst of both worlds: the complexity of token management *and* a server-side blocklist lookup on every request.

```mermaid
sequenceDiagram
    participant Client
    participant Server

    Client->>Server: POST /login (username, password)
    Server->>Server: verify credentials
    Server->>Server: sign JWT with secret
    Server->>Client: 200 token eyJ...

    Client->>Server: GET /profile (Authorization Bearer eyJ...)
    Server->>Server: verify signature and expiry
    Server->>Server: req.user = decoded payload
    Server->>Client: 200 profile data
```
*No store lookup on the second request — validation is pure cryptography, which is what makes tokens stateless.*

The other surface to understand is where the token is stored on the client. `localStorage` is simple but accessible to JavaScript, making it vulnerable to XSS attacks. A `HttpOnly` cookie avoids XSS but reintroduces CSRF exposure. There is no free lunch; the right choice depends on your threat model.

### Cookies and Security Flags

Whether your credential is a session ID or a token stored in a cookie, the cookie flags are non-negotiable in production:

| Flag | What it does |
|------|-------------|
| `HttpOnly` | Prevents JavaScript from reading the cookie. Blocks XSS-based cookie theft. |
| `Secure` | Cookie only sent over HTTPS. Never set this off in production. |
| `SameSite=Strict` or `SameSite=Lax` | Controls whether the browser sends the cookie on cross-site requests. The primary CSRF defense. `Lax` is a safe default for most apps; `Strict` is stronger but breaks some OAuth flows. |
| `Max-Age` / `Expires` | Session cookies (no expiry) vanish when the browser closes. Persistent cookies survive. |

### Password Handling

Before a session or token can be issued, credentials must be verified. Password storage is one of the few places in web development where "roll your own" is genuinely dangerous. The rule is absolute: **use bcrypt (or Argon2id)**. These are adaptive, slow-by-design hashing algorithms that make brute-force attacks prohibitively expensive. Never store plaintext passwords. Never use SHA-256 or MD5 — they are fast by design, which is exactly wrong for passwords.

The `bcrypt` npm package is the standard in the Node ecosystem. It exposes two functions you need:

- `bcrypt.hash(plaintext, saltRounds)` — hashes and salts a password; store the result.
- `bcrypt.compare(plaintext, storedHash)` — safely compares an input against a stored hash; returns a boolean.

The `saltRounds` parameter controls the work factor. A value around 10–12 is a reasonable default; verify current guidance against the bcrypt documentation for your hardware.

### The Middleware Pipeline for Auth

Putting it all together, a protected route in Express looks like a short pipeline:

```
Request → [parse cookie/header] → [authenticate] → [authorize role] → [handler]
```

Each step is a separate, single-responsibility middleware function. The authenticate step produces `req.user`. The authorize step consumes `req.user.role`. The handler consumes `req.user` for business logic. None of these functions know about each other; they communicate only through the `req` object.

---

## The Workflow (copy this)

This workflow builds a minimal but complete auth system using JWTs, since they require no external store and are easiest to run locally. The concepts transfer directly to sessions.

**Prerequisites:** Node, npm, a terminal.

**1. Initialize the project.**

```bash
mkdir express-auth-demo && cd express-auth-demo
npm init -y
npm install express jsonwebtoken bcrypt
```

> Note: `jsonwebtoken` is the standard JWT library in the Node ecosystem. Check npm for the current version before pinning in production.

**2. Create your entry file.**

```bash
touch index.js
```

**3. Set up the base Express app with a fake user database.**

At the top of `index.js`, require dependencies and define a tiny in-memory "database." In a real app this would be Postgres, MongoDB, etc.

```js
const express = require('express');
const jwt = require('jsonwebtoken');
const bcrypt = require('bcrypt');

const app = express();
app.use(express.json());

// Never hardcode secrets in source. Use environment variables.
// For this demo, we use a placeholder. In production: process.env.JWT_SECRET
const JWT_SECRET = 'replace-with-a-long-random-env-variable';
const SALT_ROUNDS = 10;

// Fake user store — in production this is a database
const users = []; // will be seeded below
```

**4. Seed one user with a hashed password.**

This runs once at startup to give you something to log in with:

```js
// Seed a user on startup
(async () => {
  const hash = await bcrypt.hash('hunter2', SALT_ROUNDS);
  users.push({ id: 'u1', username: 'alice', passwordHash: hash, role: 'admin' });
  const hash2 = await bcrypt.hash('password', SALT_ROUNDS);
  users.push({ id: 'u2', username: 'bob', passwordHash: hash2, role: 'user' });
  console.log('Users seeded');
})();
```

**5. Write the login route.**

The login route is the only public endpoint. It validates credentials and issues a token.

```js
app.post('/login', async (req, res) => {
  const { username, password } = req.body;

  const user = users.find(u => u.username === username);
  if (!user) {
    // Do NOT say "user not found" — that reveals whether the username exists.
    return res.status(401).json({ error: 'Invalid credentials' });
  }

  const match = await bcrypt.compare(password, user.passwordHash);
  if (!match) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }

  // Issue a token. Include only what downstream needs; never include the password hash.
  const token = jwt.sign(
    { sub: user.id, username: user.username, role: user.role },
    JWT_SECRET,
    { expiresIn: '1h' }
  );

  res.json({ token });
});
```

**6. Write the `authenticate` middleware.**

This is the core auth middleware. It reads the `Authorization` header, verifies the token, and populates `req.user`.

```js
function authenticate(req, res, next) {
  const authHeader = req.headers['authorization'];
  if (!authHeader || !authHeader.startsWith('Bearer ')) {
    return res.status(401).json({ error: 'Missing or malformed Authorization header' });
  }

  const token = authHeader.slice(7); // strip "Bearer "

  try {
    const payload = jwt.verify(token, JWT_SECRET);
    req.user = payload; // { sub, username, role, iat, exp }
    next();
  } catch (err) {
    // jwt.verify throws on expired or invalid tokens
    return res.status(401).json({ error: 'Invalid or expired token' });
  }
}
```

**7. Write the `requireRole` middleware factory.**

This is a small factory function that returns a middleware. It reads `req.user.role` — which was set by `authenticate` — and either passes control or returns a 403.

```js
function requireRole(role) {
  return function (req, res, next) {
    if (!req.user) {
      // authenticate should have run first; this is a programming error
      return res.status(401).json({ error: 'Not authenticated' });
    }
    if (req.user.role !== role) {
      return res.status(403).json({ error: 'Insufficient permissions' });
    }
    next();
  };
}
```

**8. Wire up protected routes.**

```js
// Any authenticated user can reach this
app.get('/profile', authenticate, (req, res) => {
  res.json({ message: `Hello, ${req.user.username}`, role: req.user.role });
});

// Only admins can reach this
app.get('/admin/dashboard', authenticate, requireRole('admin'), (req, res) => {
  res.json({ message: 'Welcome to the admin dashboard' });
});
```

**9. Start the server.**

```js
app.listen(3000, () => console.log('Listening on http://localhost:3000'));
```

**10. Test with curl.**

```bash
# Step 1: Login as alice (admin)
curl -s -X POST http://localhost:3000/login \
  -H "Content-Type: application/json" \
  -d '{"username":"alice","password":"hunter2"}'
# Returns: {"token":"eyJ..."}

# Copy the token and set it:
TOKEN="paste_token_here"

# Step 2: Access profile — should succeed
curl -s http://localhost:3000/profile \
  -H "Authorization: Bearer $TOKEN"
# Returns: {"message":"Hello, alice","role":"admin"}

# Step 3: Access admin route as alice — should succeed (role: admin)
curl -s http://localhost:3000/admin/dashboard \
  -H "Authorization: Bearer $TOKEN"
# Returns: {"message":"Welcome to the admin dashboard"}

# Step 4: Login as bob (user role)
TOKEN_BOB=$(curl -s -X POST http://localhost:3000/login \
  -H "Content-Type: application/json" \
  -d '{"username":"bob","password":"password"}' | node -e "process.stdin.resume();let d='';process.stdin.on('data',c=>d+=c);process.stdin.on('end',()=>console.log(JSON.parse(d).token))")

# Step 5: Bob hits admin route — should get 403
curl -s http://localhost:3000/admin/dashboard \
  -H "Authorization: Bearer $TOKEN_BOB"
# Returns: {"error":"Insufficient permissions"}

# Step 6: Unauthenticated request — should get 401
curl -s http://localhost:3000/profile
# Returns: {"error":"Missing or malformed Authorization header"}
```

You should see 200 for authenticated requests with the right role, 401 for missing/bad credentials, and 403 for the wrong role. If you do, the mental model is working.

---

## Produce the Artifact

Below is the full, self-contained file. Copy it, run it, and extend it.

```js
// index.js — Express JWT auth demo
// npm install express jsonwebtoken bcrypt

const express = require('express');
const jwt = require('jsonwebtoken');
const bcrypt = require('bcrypt');

const app = express();
app.use(express.json());

const JWT_SECRET = process.env.JWT_SECRET || 'dev-secret-replace-in-prod';
const SALT_ROUNDS = 10;

// ---------------------------------------------------------------------------
// Fake in-memory user store
// ---------------------------------------------------------------------------
const users = [];

(async () => {
  users.push({
    id: 'u1',
    username: 'alice',
    passwordHash: await bcrypt.hash('hunter2', SALT_ROUNDS),
    role: 'admin',
  });
  users.push({
    id: 'u2',
    username: 'bob',
    passwordHash: await bcrypt.hash('password', SALT_ROUNDS),
    role: 'user',
  });
  console.log('Seeded 2 users. Server starting...');
})();

// ---------------------------------------------------------------------------
// Auth middleware
// ---------------------------------------------------------------------------

/** Verifies the Bearer token and populates req.user. Returns 401 on failure. */
function authenticate(req, res, next) {
  const authHeader = req.headers['authorization'];
  if (!authHeader || !authHeader.startsWith('Bearer ')) {
    return res.status(401).json({ error: 'Missing or malformed Authorization header' });
  }

  const token = authHeader.slice(7);

  try {
    req.user = jwt.verify(token, JWT_SECRET);
    next();
  } catch {
    res.status(401).json({ error: 'Invalid or expired token' });
  }
}

/** Returns middleware that allows only the given role. Returns 403 otherwise. */
function requireRole(role) {
  return (req, res, next) => {
    if (!req.user) return res.status(401).json({ error: 'Not authenticated' });
    if (req.user.role !== role) return res.status(403).json({ error: 'Insufficient permissions' });
    next();
  };
}

// ---------------------------------------------------------------------------
// Routes
// ---------------------------------------------------------------------------

/** Public: authenticate and receive a token */
app.post('/login', async (req, res) => {
  const { username, password } = req.body ?? {};
  if (!username || !password) {
    return res.status(400).json({ error: 'username and password are required' });
  }

  const user = users.find(u => u.username === username);
  if (!user || !(await bcrypt.compare(password, user.passwordHash))) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }

  const token = jwt.sign(
    { sub: user.id, username: user.username, role: user.role },
    JWT_SECRET,
    { expiresIn: '1h' }
  );

  res.json({ token });
});

/** Protected: any authenticated user */
app.get('/profile', authenticate, (req, res) => {
  res.json({ username: req.user.username, role: req.user.role });
});

/** Protected: admins only */
app.get('/admin/dashboard', authenticate, requireRole('admin'), (req, res) => {
  res.json({ message: 'Welcome to the admin dashboard', user: req.user.username });
});

// ---------------------------------------------------------------------------
// Start
// ---------------------------------------------------------------------------
app.listen(3000, () => console.log('Listening on http://localhost:3000'));
```

**What to add on your own (to deepen understanding):**

1. Add a `/logout` endpoint. With JWTs, true logout requires a blocklist (see Pitfalls). What does that reveal about stateless tokens?
2. Add a second role, `'moderator'`, and a route only moderators can reach.
3. Swap `requireRole('admin')` for a more flexible `requireRole('admin', 'moderator')` that accepts multiple allowed roles.
4. Try setting `expiresIn: '5s'` and observe the 401 you get once the token expires.

---

## Pitfalls

### 1. Using 401 and 403 backwards

This is extremely common. The semantics are precise:

- **401 Unauthorized** — the request lacks valid authentication. The client should log in and try again.
- **403 Forbidden** — the request is authenticated (we know who you are), but you do not have permission. Logging in differently will not help.

A common mistake: returning 401 when an authenticated user tries to access an admin route. That tells the client "try logging in," which is wrong — they *are* logged in. Return 403. The fix: let `authenticate` own all 401s, and let `requireRole` own all 403s. Keep them separate.

### 2. Logging "user not found" vs "wrong password" separately

Differentiating between "no such user" and "wrong password" in your error response reveals whether usernames exist in your system — a real information leak. Always return the same generic message (`'Invalid credentials'`) and the same HTTP status (401) for both cases. Take the same amount of time for both too — a timing difference can also leak information (use `bcrypt.compare` for both paths, or a dummy compare when the user is not found).

### 3. Storing the JWT secret in source code

The `JWT_SECRET` must be a long, random string kept out of version control and loaded from the environment. If it leaks, anyone can forge tokens for any user, including admins. In the demo above, the fallback `'dev-secret-replace-in-prod'` is only acceptable in local dev. Use `process.env.JWT_SECRET` and fail loudly at startup if it's absent in production.

### 4. JWT revocation is not free

A JWT is valid until it expires, full stop. If a user changes their password, the old token is still valid. If an account is suspended, tokens for that account are still valid. Teams often discover this the hard way. Your options:

- **Short expiry + refresh tokens:** Access tokens expire in 15 minutes; a longer-lived refresh token is used to issue new access tokens. The refresh token *can* be stored server-side and revoked. This is the standard solution.
- **Token blocklist:** Store revoked token IDs (the `jti` claim) in Redis until their natural expiry. Adds a lookup per request — you now have a hybrid system.
- **Re-query the database on every request:** Defeats the purpose of JWTs but some teams do it anyway.

There is no clean answer. If instant revocation is a hard requirement, server-side sessions may genuinely be the better choice.

### 5. Forgetting to run `authenticate` before `requireRole`

`requireRole` reads `req.user`, which is set by `authenticate`. If you register `requireRole` without `authenticate`, `req.user` is undefined and you'll either throw a TypeError or always 401. The safeguard in the artifact is the `if (!req.user)` check in `requireRole` — but the real fix is to never call `requireRole` without `authenticate` preceding it in the middleware stack.

### 6. CSRF attacks on cookie-based auth

If you store tokens (or session IDs) in cookies, the browser will send them automatically on every request to your domain — including requests triggered by malicious sites. Defenses:

- Set `SameSite=Lax` or `SameSite=Strict` on your cookie. This is your primary defense and is supported in all modern browsers.
- For `SameSite=None` (needed for cross-site auth flows), pair it with a CSRF token in a request header.
- If you use `Authorization: Bearer` (header-based, as in this lesson), CSRF is not a concern — cross-site requests cannot set arbitrary headers.

### 7. Putting sensitive data in the JWT payload

JWT payloads are **base64-encoded, not encrypted**. Anyone with the token can decode the payload (try jwt.io). Never put password hashes, credit card numbers, SSNs, or anything else sensitive in a JWT payload. The signing only guarantees integrity (it has not been tampered with), not confidentiality. If you need to store sensitive claims, use JWE (JSON Web Encryption) or keep that data server-side and put only an opaque user ID in the token.

### 8. Using fast hashes for passwords

SHA-256, SHA-512, and MD5 are designed to be fast. That is exactly wrong for password hashing, because an attacker with a GPU can compute billions of SHA-256 hashes per second. bcrypt and Argon2id are intentionally slow and include a salt. Never hash passwords without a library purpose-built for it.

### 9. Skipping the `HttpOnly` flag

If you store tokens in cookies without `HttpOnly`, any XSS vulnerability in your app can steal the token. Always set `HttpOnly`. If you store tokens in `localStorage` instead of cookies, they're naturally inaccessible to other origins but readable by any JavaScript running on your page — meaning XSS is still a risk. Understand your threat model and make an explicit choice.

### 10. Comparing role strings directly when roles can evolve

`requireRole('admin')` works fine when roles are simple strings. As your system grows, roles often become hierarchical or permission-based (RBAC/ABAC). A string equality check breaks down. Plan the data model for your roles early; changing it later requires migrating tokens (or at minimum issuing new ones).

---

## Terms Used

**Authentication (AuthN)**
The process of verifying a claimed identity. The question is "who are you?" The output is a trusted `req.user` object.

**Authorization (AuthZ)**
The process of deciding whether an authenticated identity has permission to do something. The question is "are you allowed?" The output is `next()` or a `403 Forbidden`.

**Session (server-side)**
A server-stored record of an authenticated user's identity, keyed by an opaque session ID sent to the client in a cookie. The server owns the truth; revocation is immediate by deleting the record.

**Session store**
The backing storage for session data — in-memory (default, single-process only), Redis, a database, etc. All server instances in a cluster must share the same store.

**JWT (JSON Web Token)**
A compact, URL-safe token format consisting of a header, payload, and signature, all base64-encoded and dot-separated. The server verifies the signature; the payload contains the claims (identity, role, expiry). No server-side storage required.

**Bearer token**
A token included in the `Authorization: Bearer <token>` HTTP header. The name means "whoever bears this token is granted access."

**`req.user`**
The conventional property set by auth middleware to communicate authenticated identity to downstream handlers. There is nothing magic about the name; it is a convention the Node community has settled on.

**`HttpOnly` cookie**
A cookie flag that instructs the browser to withhold the cookie from JavaScript (`document.cookie`). Prevents XSS-based cookie theft.

**`Secure` cookie**
A cookie flag that instructs the browser to send the cookie only over HTTPS.

**`SameSite` cookie**
A cookie attribute controlling whether the browser sends the cookie on cross-origin requests. `Lax` (the safe default) allows the cookie on top-level navigations but blocks it on sub-resource requests from third-party sites. `Strict` blocks it entirely on cross-site requests.

**CSRF (Cross-Site Request Forgery)**
An attack where a malicious site tricks a victim's browser into making authenticated requests to your API, exploiting the fact that browsers automatically include cookies. Mitigated by `SameSite`, CSRF tokens, or using header-based Bearer auth.

**bcrypt**
A password-hashing function designed to be computationally expensive and to include a random salt. The work factor is configurable, allowing you to make it harder as hardware improves.

**Salt**
A random value mixed into a password before hashing so that two identical passwords produce different hashes, defeating rainbow-table and batch attacks.

**Refresh token**
A longer-lived credential, stored server-side, used to issue new short-lived access tokens. Allows revocation without the drawbacks of long-lived JWTs.

**`jti` claim**
The JWT ID — a unique identifier for a specific token instance. Used in blocklists to revoke individual tokens.

**RBAC (Role-Based Access Control)**
An authorization model where permissions are attached to roles, and users are assigned roles. `requireRole('admin')` is a minimal RBAC implementation.

**401 Unauthorized**
HTTP status meaning: you are not authenticated. Send credentials and try again.

**403 Forbidden**
HTTP status meaning: you are authenticated, but you do not have permission. Changing credentials will not help.

---

## Going Deeper

You now understand the two dominant auth patterns and can implement each as Express middleware. There is a lot of territory adjacent to this:

- **`express-session` + `connect-redis`**: The production-grade session stack. `express-session` handles the cookie and session object; a Redis-backed store makes it safe to run multiple server instances. The mental model is identical to what you built here, but the plumbing is handled for you.
- **Passport.js**: A strategy-based auth library that wraps many providers (local, OAuth, SAML) behind a common interface. It still uses the same `req.user` convention you learned here — it just automates the credential verification step.
- **OAuth 2.0 and OpenID Connect**: What happens when you want to delegate authentication to a third party (Google, GitHub, your company's identity provider). The flows are more complex, but the end result is still: an authenticated user, a `req.user`, a token.
- **Refresh token rotation**: A security pattern where each use of a refresh token issues a new refresh token and invalidates the old one. If a token is stolen and used, the legitimate user's next refresh will detect the conflict.
- **Argon2id**: The current winner of the Password Hashing Competition and generally recommended over bcrypt for new systems. Verify current recommendations when choosing.

**Bridge to rung 8 — Structuring a Real App in Layers:**

Notice that everything in this lesson is mixed into `index.js` — routes, middleware, password logic, user lookup. In a real application, auth logic belongs in its own module (e.g., `middleware/auth.js`), password validation belongs in a service (`services/userService.js`), and your route files should not know how JWTs are structured. Rung 8 shows you exactly how to draw those lines: keeping HTTP at the edges and pushing business logic into framework-agnostic services, so that your core logic survives a framework swap and your tests don't have to fake `req` and `res`.
