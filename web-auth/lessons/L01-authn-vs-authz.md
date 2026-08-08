# Lesson 1 — The Two Questions: Authentication vs Authorization

> **The dangerous thing about insecure auth**: it looks completely identical to secure auth on the happy path — the lock icon is green, the user gets in, nobody notices anything is wrong until someone who shouldn't be there walks through the door.

**Tier:** Beginner  ·  **Lesson handle:** A one-page glossary defining authentication, authorization, credential, session, token, and password hashing — each with a "what breaks if you get this wrong" sentence — plus a sketch of a single login request/response cycle.

---

## Intuition

Picture a nightclub on a Saturday night.

At the front door, there is a bouncer holding a clipboard and a UV flashlight. You hand over your ID. The bouncer checks the photo matches your face, checks the birthdate to confirm you are old enough, checks the hologram to confirm the ID is not a fake. That entire process — "is this person who they claim to be, and can we verify it?" — is **authentication**. The bouncer is asking one question: *Who are you?*

You pass the check. The bouncer snaps a wristband onto your wrist — blue for general admission, gold for VIP, red for staff-only backstage access. From this point on, nobody at the door cares who you are anymore. What they care about is the color of the wristband. The bartender on the VIP floor glances at it. The security guard at the backstage corridor glances at it. They are asking a completely different question: *What are you allowed to do?* That is **authorization**.

Notice how these are two entirely separate jobs, done by different people, at different moments, using different evidence. The bouncer at the door does not follow you around inside. The bartender on the VIP floor does not re-examine your driver's license every time you order a drink.

Now here is where HTTP makes everything harder. Imagine the bouncer suffers from a peculiar medical condition: the instant you walk past him, he forgets you exist. Completely. Amnesia, total and immediate. You could turn around one second later, walk back up, and he would have no memory of you whatsoever. He would need to check your ID all over again.

That is HTTP. Every single request the browser sends to the server is, from the server's perspective, a stranger walking up to the door for the first time. The protocol carries no memory between requests. There is no running conversation, no built-in notion of "this is the same person who was just here." If you load a page, and then click a link, those are two completely independent events as far as the server is concerned.

This statelessness is not a bug — it is what makes HTTP scale beautifully. But it creates the central problem that the entire field of web authentication is designed to solve: how do you make the amnesiac bouncer remember you, or at least let you carry proof that he already checked you, so you do not have to re-prove your identity from scratch on every single request?

The answer is: you carry something. After the first check, the server hands you some kind of proof — a wristband analogue — that you present on every subsequent request. That proof is either a **session** (the server holds a record; you hold a reference to it) or a **token** (the proof itself is self-contained, travels with you). The whole guide is about how to issue, carry, validate, and eventually revoke that proof safely.

But before any of that is possible, you need to get through the door the first time. And to get through the door, you need a **credential**.

---

## What's actually happening

### Authentication and authorization are different questions with different machinery

Authentication asks: *Is this entity who they claim to be?* It is about **identity**. The server is trying to establish, with some confidence, that the human (or service) on the other end is a specific, previously-registered entity.

Authorization asks: *Is this authenticated entity permitted to perform this specific action on this specific resource?* It is about **permission**. The server is consulting a policy — sometimes a simple role table, sometimes an elaborate rules engine — to decide whether the identity that was just established is allowed to do what it is trying to do.

These two questions are completely separable, and in well-designed systems they are handled by separate layers of code. You authenticate once, early in the request lifecycle. You authorize on every action, potentially many times per request.

```mermaid
sequenceDiagram
    participant U as Browser
    participant S as Server
    U->>S: Login with credential
    S-->>U: Identity established (authn, once)
    U->>S: Request action A
    S->>S: Authorize action A
    S-->>U: Response A
    U->>S: Request action B
    S->>S: Authorize action B
    S-->>U: Response B
```
*Authentication runs once at ingress; authorization is re-checked fresh for every action.*

**The cost of conflating them is high.** A system that checks permissions in a way that secretly re-checks identity will get confused in systematic ways. If a user is legitimately authenticated but has lost a particular permission, a conflated check might deny them in a way that looks like an authentication failure — forcing them to log in again rather than showing a clean "you don't have access to this" message. Worse, if you write authorization logic that assumes "if the user is logged in, they can do this," you have skipped authorization entirely and are relying on authentication as a proxy for permission. That is a privilege-escalation vulnerability waiting to happen: any authenticated user, regardless of role, gets access.

The habit to build early: before writing any guard or check, ask yourself out loud — am I checking *who this is*, or am I checking *what they may do*? Name it. The naming forces clarity.

### HTTP statelessness — every request is a stranger

HTTP is a request/response protocol with no built-in session layer. A connection is opened, a request is sent, a response comes back, and the connection may be closed. The server does not retain any state about that exchange. The next request — even from the same browser, one millisecond later — arrives with no automatic link to the previous one.

This is worth sitting with because it is counterintuitive. You experience the web as a continuous session: you log in, you browse around, you feel "logged in." But that subjective continuity is an illusion constructed by the application layer on top of a fundamentally stateless transport. The server does not natively know it is you. It only knows because you are carrying proof.

What kind of proof can you carry? A few options exist, and they form a spectrum from "re-proving identity from scratch" to "presenting a pre-issued token":

- **Re-send the credential every request.** Basic Authentication does this — the browser sends your username and password, encoded, on every single request. This works but is costly and risky: the credential is in flight constantly.
- **Present a reference to server-held state.** After login, the server records a session, hands you an opaque ID, and you present that ID on every subsequent request. The server looks it up. This is the classic session cookie approach.
- **Present a self-contained proof.** The server issues you a signed token that contains your identity claims. You present it on each request; the server verifies the signature without needing to look anything up. This is the JWT approach.

```mermaid
flowchart LR
    A["Re-send credential<br/>every request"] --> B["Present a reference to<br/>server-held state (session)"]
    B --> C["Present a self-contained<br/>signed proof (token)"]
```
*All three carry proof forward across stateless requests, trading exposure and cost differently.*

All of these are answers to the same problem: making the amnesiac bouncer remember you. Rungs 2 through 5 dig into each of these in detail. For now, the important thing is understanding *why* the problem exists.

### The credential problem — never store what you do not need to verify

A **credential** is the secret an entity presents to prove their identity. For human users, the classic credential is a password. Here is the fundamental problem: the server needs to be able to verify passwords, but should never be in a position to recover them.

Why? Because databases get stolen. It happens constantly — to large companies with large security budgets and small companies with none. If your database contains plaintext passwords, every user's password is immediately compromised when your database leaks. Users reuse passwords across sites. A breach of your system becomes a breach of their bank, their email, their entire digital life.

The answer is **password hashing**. Instead of storing the password, you store the output of a one-way function applied to the password. One-way means: given the output, you cannot computationally reverse it back to the input in any practical timeframe. When a user logs in, you run the same function on the password they typed and compare the output to what you stored. If the outputs match, the password was correct. You never need to store or recover the original.

But not all hash functions are created equal for this purpose. General-purpose hash functions — the kind designed for checksumming files or signing messages — are built to be *fast*. A modern computer can compute billions of them per second. This is catastrophic for password storage, because an attacker who steals your database can run through a dictionary of common passwords at billions of guesses per second until they find matches.

Password-hashing functions are deliberately, intentionally *slow*. They are designed to be computationally expensive — the kind of expensive where even a modern GPU can only evaluate thousands or tens of thousands of them per second, not billions. The slowness is the security property. It makes brute-force dictionary attacks impractical. The family of functions designed for this purpose — bcrypt, scrypt, Argon2, and similar — are what you should reach for. The exact cost parameters (how slow to make it) are a calibration question above rung 1; qualitatively, "slow enough that an attacker would need months to crack a stolen database" is the target.

**Salting** is the companion technique. A salt is a random value generated fresh for each user, stored alongside the hash. Before hashing, you prepend (or append) the salt to the password. This means that two users with the same password produce different stored hashes. It also defeats precomputed rainbow tables — an attacker cannot build a lookup table of "hash → password" ahead of time, because they would need a separate table for every possible salt value.

The login operation becomes: look up the user record, retrieve their stored salt and hash, prepend the salt to the typed password, hash it with the same slow function, and do a **constant-time comparison** of the result to the stored hash. Constant-time is important: a naive string comparison that short-circuits on the first mismatched byte leaks timing information that can be exploited to discover the correct hash one byte at a time. Use the comparison function your hashing library provides.

### The credential/session/token trio

These three concepts form the vocabulary for the rest of the guide, so it is worth being precise:

**Credential**: The secret that proves identity at login time. Classically a password; also a hardware key, biometric, one-time code, etc. Credentials are for *initial* authentication — the door check. You should not be handing your credential to the server on every request; that is expensive and increases exposure. The credential's job is to get you past the door once.

**Session**: A server-side record that represents an ongoing authenticated context. After verifying your credential, the server creates a session, stores it (in memory, in a database, in a cache), and hands you back an opaque session ID — a random, unguessable identifier with no meaningful content. On every subsequent request, you present this ID, the server looks up the session, and recovers the identity and state associated with it. The session is *stateful*: the server must hold state. The ID is worthless without the server's record.

**Token**: A self-contained proof of identity or authorization, typically signed by the server. Unlike a session ID, a token carries claims directly — "this is user 42, with these roles, valid until this timestamp." The server does not need to look anything up; it just verifies the signature and reads the claims. Tokens are *stateless* from the server's perspective. The downside is that you cannot easily revoke a token that has not yet expired — there is no record to delete.

The spectrum these form is: **one-time proof** (credential, used once at login) → **ongoing proof by reference** (session ID, requires server lookup) → **ongoing proof by value** (token, self-verifying). Each step along the spectrum trades server-side control for scalability. The right choice depends on your system's requirements — a theme rung 5 explores in depth.

```mermaid
flowchart TD
    A["Ongoing proof needed"] --> B{"Server holds state?"}
    B -->|"Yes - session ID"| C["Look up session record<br/>on every request"]
    B -->|"No - token"| D["Verify signature locally,<br/>no lookup"]
    C --> E["Easy to revoke immediately"]
    D --> F["Cannot revoke before expiry"]
```
*The session/token choice is really a choice about where the state — and the revocation power — lives.*

---

## The workflow (copy this)

Here is a login flow traced step by step. This is the sequence every web application executes, whether it is written in Python, Go, Node, or anything else. The specific code varies; the logic does not.

**Step 1: User submits the login form.**
The browser sends a POST request to the login endpoint. The request body contains the username (or email) and the password. The password travels in the request body over HTTPS — the TLS layer encrypts it in transit, so it is not readable by network observers.

**Step 2: Server looks up the user record.**
The server receives the username, queries the database for a record matching that username. If no record exists, the server should respond with a generic error — "invalid username or password" — without distinguishing which was wrong. Distinguishing them would let an attacker enumerate valid usernames.

**Step 3: Server retrieves the stored salt and hash.**
The user record contains two fields relevant here: the salt (random bytes generated when the user originally set their password) and the password hash (the output of the slow hash function applied to salt + original password).

**Step 4: Server hashes the submitted password.**
The server takes the password the user just typed, prepends (or combines) the stored salt, and runs it through the same slow password-hashing function that was used at registration. This produces a candidate hash.

**Step 5: Constant-time comparison.**
The server compares the candidate hash to the stored hash using a constant-time comparison function. If they match, the password is correct. If not, authentication fails.

**Step 6: On failure — respond generically.**
Return a 401 or redirect back to the login form with a generic "invalid credentials" message. Do not say which field was wrong. Apply rate limiting or account lockout logic here to slow brute-force attempts. Do not expose which account exists.

**Step 7: On success — establish ongoing proof.**
The server now knows who this is. It needs to issue something the user can carry on future requests. Classically: create a server-side session record, generate a random opaque session ID, store the session (user ID, issue time, expiry) keyed by that ID, and set a cookie on the response containing the session ID. Future requests present this cookie; the server looks up the session and recovers the identity without repeating steps 2–5.

**Step 8: Return a success response.**
The browser follows any redirect, the session cookie is set, and the user is "logged in" — meaning: subsequent requests carry the session ID, which the server can look up to remember who they are.

This is the skeleton. Every rung of this guide adds detail, nuance, or alternatives to some part of this skeleton. Rung 2 focuses on step 7 in depth. Rungs 3 and 4 examine the security properties of what you put in that cookie. Rungs 5 through 8 replace the session with tokens and examine the tradeoffs.

---

## Produce the artifact

Copy this template. Fill in the "what breaks" column from memory first; then come back and check your answers against the definitions above. The login sketch at the bottom forces you to hold the whole flow in one view.

```
=============================================================
WEB AUTH FOUNDATIONS — ONE-PAGE GLOSSARY
=============================================================

TERM                  | PLAIN-ENGLISH DEFINITION                        | WHAT BREAKS IF YOU GET THIS WRONG
----------------------|-------------------------------------------------|---------------------------------------------------
Authentication        | Verifying that an entity is who they claim      | You let strangers in — or you demand re-proof
                      | to be. The "who are you?" question.             | at every action, building a broken UX.

Authorization         | Determining what an authenticated entity is     | Authenticated users reach things they shouldn't,
                      | permitted to do. The "what may you do?"         | or you conflate it with authn and get a system
                      | question.                                       | that can't clearly say "you lack permission."

Credential            | The secret presented at login time to prove     | If credentials travel on every request, exposure
                      | identity. Classically a password; also keys,   | multiplies. If stored reversibly, a DB breach
                      | OTP codes, biometrics.                         | gives attackers real passwords.

Session               | A server-side record of an authenticated        | If you skip sessions, you either re-check the
                      | context, referenced by an opaque ID the         | credential every request (expensive, risky) or
                      | client carries (usually a cookie).             | have no ongoing identity at all.

Token                 | A self-contained, signed proof of identity      | If tokens aren't verified properly (wrong alg,
                      | or authorization. Claims travel inside it;     | missing exp check), anyone can forge identity.
                      | server validates the signature, not a DB.      | If issued forever, you can't revoke a stolen one.

Password hashing      | A one-way, deliberately slow transformation     | Plaintext or reversible storage: one DB breach
                      | of a password. Produces a hash you can         | exposes every user's password everywhere they
                      | compare to but cannot reverse. Uses a salt     | reused it. Fast hashes: attackers brute-force
                      | to defeat precomputed lookups.                 | millions of guesses per second.

Salt                  | A random value generated per user, combined     | Without salts, two users with the same password
                      | with their password before hashing to make     | share a hash, and rainbow tables work instantly.
                      | each hash unique.                              |

Stateless             | A protocol or system that retains no memory     | Building auth on top of stateless HTTP without
(HTTP sense)          | between requests. Each request is              | any proof-carrying mechanism means every
                      | self-contained.                                | request is anonymous.

Login                 | The process of presenting a credential,         | A login that "succeeds" without actually
                      | verifying it server-side, and receiving back   | verifying the credential is an open door.
                      | an ongoing proof (session or token).           |

=============================================================
LOGIN FLOW — SINGLE REQUEST/RESPONSE SKETCH
=============================================================

  Browser                                     Server
  -------                                     ------
  POST /login                   ─────────►   Receive username + password
  { username, password }                      │
  (over HTTPS)                                ▼
                                              Look up user record by username
                                              │
                                              ▼
                                              Retrieve stored salt + hash
                                              │
                                              ▼
                                              Hash( salt + submitted_password )
                                              │
                                              ▼
                                              Constant-time compare
                                              ├── FAIL ──► 401, generic error,
                                              │            rate-limit check
                                              │
                                              └── PASS ──► Create session record
                                                           Generate random session ID
                                                           Store { userId, expiry }
                                                           │
                                                           ▼
  Set-Cookie: sessionId=<opaque> ◄──────────  200 OK + Set-Cookie header

  (All future requests carry the cookie;
   server looks up sessionId to recover
   identity without re-checking password)
=============================================================
```

---

## Pitfalls

**Pitfall 1: Conflating authentication with authorization**
The tell: you have a function called `checkPermissions()` that, somewhere inside it, re-verifies the user's identity (looks them up in the database, checks their password hash, or re-validates their token from scratch) rather than consulting a policy about what their already-established identity is allowed to do. Or you write `if (user.isLoggedIn) { allowAccess() }` — using "is authenticated" as a proxy for "is authorized."
Fix: name which question each guard answers before you write it. The authentication check runs once, at request ingress, and produces an identity object. Every authorization check downstream receives that identity object and consults a policy — it does not re-prove identity.

**Pitfall 2: Storing passwords reversibly**
The tell: your user table has a `password` column that stores a value you could, in principle, decrypt or display. MD5, SHA-1, or AES encryption of passwords all count as reversible for this purpose (MD5/SHA-1 are not encryption, but they are fast and reversible via rainbow tables; AES can be decrypted if the key is stolen with the DB).
Fix: use a purpose-built password hashing function from the bcrypt/scrypt/Argon2 family. These are designed specifically for password storage, not for general-purpose hashing. The output is not decryptable; it is only comparable.

**Pitfall 3: Using a fast general-purpose hash for passwords**
The tell: you are hashing passwords with SHA-256, SHA-512, or a similar function you might use to sign a JWT or checksum a file. These functions run in nanoseconds per hash on modern hardware. An attacker with your database and a GPU can evaluate billions of guesses per second.
Fix: use bcrypt, scrypt, or Argon2. The function is intentionally slow — measured in milliseconds, not nanoseconds. The exact cost tuning is a calibration, but "takes roughly 100–300ms on your server hardware" is a reasonable qualitative target. Your password hashing library will have a recommended default cost factor; start there.

**Pitfall 4: Rolling your own hashing or salting**
The tell: you are generating a salt by calling `Math.random()` or using the current timestamp, or you are implementing the hash iteration yourself with a loop around SHA-256, or you are concatenating salt and password in a way you invented.
Fix: use the salt generation built into your password hashing library. bcrypt generates and embeds the salt for you. Argon2 libraries do the same. The salt needs to come from a cryptographically secure random source. The iteration and memory parameters need to be tuned by people who study these attacks professionally. Do not invent your own; use the library as intended.

**Pitfall 5: Treating a successful login as permanent**
The tell: you verify credentials once, set a cookie or token, and then never re-verify. The session never expires. There is no idle timeout. A stolen session cookie from a year ago still works. Alternatively, you check authentication at the login endpoint but not on subsequent API endpoints — a user who crafts a direct request to `/api/admin/users` can skip the login page entirely.
Fix: every request that requires authentication must check the proof (session or token) on that request, not just trust that the user "logged in at some point." Sessions must have expiry. Sensitive operations should consider step-up authentication (re-proving identity before doing something destructive). The amnesiac bouncer model is correct — it is not a problem to solve away, it is a feature to embrace: every request must prove its right to be there.

**Pitfall 6: Using non-constant-time comparison for hashes**
The tell: after hashing the submitted password, you compare the result to the stored hash with a standard string equality check (`===`, `==`, `strcmp`, etc.). These functions return false the instant they find the first differing byte, which leaks timing information.
Fix: use a constant-time comparison function — one that always examines every byte of both strings regardless of where they differ. This is typically provided by your password hashing or cryptographic library (`crypto.timingSafeEqual` in Node.js, `hmac.compare_digest` in Python, etc.). Your password hashing library's built-in verify function will do this correctly; use it instead of extracting the hash and comparing manually.

---

## Terms used

- **Authentication**: The process of verifying that an entity is who they claim to be. Answers "who are you?" Distinct from authorization.

- **Authorization**: The process of determining what a verified identity is permitted to do. Answers "what may you do?" Consults a policy, not a credential.

- **Credential**: A secret presented to prove identity at login time. The classic example is a password. Credentials are consumed at authentication and should not travel on every request.

- **Session**: A server-side record representing an ongoing authenticated context. The server stores the session (keyed by a random opaque session ID); the client carries only the ID. The ID is meaningless without the server's backing record.

- **Token**: A self-contained proof of identity or authorization. Claims are encoded inside the token, which is cryptographically signed so the server can verify its integrity without a database lookup. Cannot easily be revoked before expiry.

- **Password hashing**: The practice of running a password through a one-way, deliberately slow function before storing it, so the original password cannot be recovered even if the stored value is stolen.

- **Salt**: A random value generated per user and combined with their password before hashing. Makes each stored hash unique even when two users share the same password. Stored alongside the hash and is not secret.

- **Stateless** (HTTP sense): A property of a protocol that retains no memory of previous requests. Each request is self-contained. HTTP is stateless by design; sessions and tokens are the application-layer solutions layered on top.

- **Login**: The end-to-end process of a user presenting a credential, the server verifying it, and the server issuing ongoing proof (a session or token) for future requests.

---

## Going deeper

**Read:**
OWASP publishes an Authentication Cheat Sheet that covers credential handling, session management, and common implementation mistakes in plain language. It is qualitative enough to be useful at this rung. Look for it on owasp.org under "Cheat Sheet Series." Similarly, their Password Storage Cheat Sheet explains why bcrypt/scrypt/Argon2 exist and what properties to look for — without requiring you to implement them.

**Practice:**
Produce the artifact above from memory, without looking at this lesson. Define each term in your own words. Write the "what breaks" column for a term you find slippery. Then sketch the login flow on a blank page — server on the right, browser on the left — and trace what moves between them and when. If you can draw it from memory, you understand the foundation.

**Reflect on the nightclub analogy:**
Where does it break down? (Hint: the wristband analogy for tokens suggests they are not revokable once issued — if you leave the club and come back in through a different door, the wristband still works even if you were thrown out. That exact problem is what rung 8 is about.)

**Bridge to Rung 2 — Sessions and Cookies:**
The login flow above ends with "set a session cookie." But how exactly does that cookie work? What makes it safe or unsafe? The server just issued an opaque ID — what stops someone from forging one, stealing it, or reusing it? Rung 2 goes inside the session mechanism: how cookies are structured, which attributes (`HttpOnly`, `Secure`, `SameSite`) provide which protections, why session IDs must be regenerated at login, and how sessions are invalidated at logout. The amnesiac bouncer gave you a wristband — rung 2 is about what that wristband is made of.
