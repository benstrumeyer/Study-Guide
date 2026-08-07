# HttpClient, Functional Interceptors, and the JWT Story

> Configure HttpClient the v22 way and build a production JWT interceptor with single-flight refresh, on immutable requests.

**Tier:** Intermediate  ·  **Lesson handle:** Write a functional interceptor that attaches a bearer token, then extend it into a real 401-refresh pipeline where ten concurrent failures trigger exactly one refresh call.

---

## Intuition

Picture airport security with a single ID-check kiosk that every passenger has to pass through before reaching the gates. The kiosk doesn't touch your boarding pass — it can't, boarding passes are printed on paper that would tear if you tried to scribble on it mid-line. Instead, the agent looks at your ID, takes a **fresh photocopy** of your boarding pass, staples a "verified" sticker to the copy, and sends the copy onward. Your original pass never changes. If your ID has expired, the agent doesn't just wave you through and hope — they pull you aside, send a runner to the passport office to get you a new one, and while that runner is out, every other expired-ID passenger who shows up gets told "wait here, someone's already gone to fix this for the whole line" instead of each one sending their own runner. One trip to the passport office serves everyone who was stuck at that moment. If the runner comes back empty-handed, the whole stalled line gets escorted to the exit rather than left standing at the kiosk forever.

That's the entire shape of this lesson. The kiosk is an **interceptor** — a checkpoint every outgoing request passes through. The photocopy-not-scribble rule is **request immutability** — you clone, you never mutate. The single runner serving the whole stalled line is **single-flight refresh** — one shared token-refresh call services every concurrent 401, not one refresh per failed request. And the escort to the exit is the **redirect to login** that fires exactly once when the runner comes back empty-handed.

Everything else in HttpClient — the interceptor chain, the FetchBackend, the progress-event split — is scaffolding around that one story. Get the JWT story right and the rest is straightforward configuration.

---

## What's actually happening

### An interceptor is DI plus RxJS, nothing more

In modern Angular, a functional interceptor is not a special framework concept bolted onto HTTP. It is a **plain function** with a specific signature that you register once at bootstrap. Strip away the ceremony and here's what it actually is:

```ts
import { HttpRequest, HttpHandlerFn, HttpEvent } from '@angular/common/http';
import { Observable } from 'rxjs';

function myInterceptor(
  req: HttpRequest<unknown>,
  next: HttpHandlerFn
): Observable<HttpEvent<unknown>> {
  // do something with req, then call next(req) — or a modified req
  return next(req);
}
```

Read that signature slowly, because it tells you everything about how interceptors compose:

- **`req: HttpRequest<unknown>`** — the request as it currently stands. Not yours to change in place; more on that below.
- **`next: HttpHandlerFn`** — a function you call to hand the request to whatever comes next in the chain (the next interceptor, or eventually the network). It returns an `Observable<HttpEvent<unknown>>`.
- **The return type** — your interceptor itself must return an `Observable<HttpEvent<unknown>>`. Usually that's just `return next(req)` or `return next(modifiedReq)`, but because it's RxJS, you can also `pipe()` operators onto whatever `next()` gives you — `catchError`, `switchMap`, `tap`, anything in the RxJS toolbox is fair game.

Nothing here is a decorator, a class, or a lifecycle hook. It's a function that happens to run inside Angular's dependency injection context, which means you can call `inject()` at the top of it to reach services — an `AuthService` for the current token, a `Router` for redirecting, an `HttpClient` for making a *separate* refresh call. That's the whole trick: **DI gives you access to services, RxJS gives you a pipeline to transform the request/response stream.** An interceptor is where those two things meet.

You register interceptors through `provideHttpClient`:

```ts
import { provideHttpClient, withInterceptors } from '@angular/common/http';

bootstrapApplication(AppComponent, {
  providers: [
    provideHttpClient(
      withInterceptors([authInterceptor, loggingInterceptor, retryInterceptor])
    ),
  ],
});
```

The array order **is** the chain order — the first function in the array is the outermost wrapper, the one that sees the request first (on the way out) and the response last (on the way back in). Section three of this lesson makes that concrete with a diagram, because getting the order wrong is one of the most common interceptor bugs.

### Immutability is not a style preference — it's enforced by the type

`HttpRequest` instances are designed to be treated as immutable. There is no supported way to reach into a request object and flip a header in place and have that change propagate. If you try something like assigning directly onto a headers-like property, you are, at best, mutating a value nobody downstream reads, and your "fix" silently does nothing — the request that actually goes over the wire is unaffected, and there's no error to tell you why your auth header never showed up on the server.

The correct move is always the same: call **`.clone()`**, pass it the fields you want changed, and use the result.

```ts
import { HttpRequest, HttpHandlerFn } from '@angular/common/http';
import { inject } from '@angular/core';

function authInterceptor(req: HttpRequest<unknown>, next: HttpHandlerFn) {
  const auth = inject(AuthService);
  const token = auth.accessToken();

  if (!token) {
    return next(req);
  }

  const authedReq = req.clone({
    headers: req.headers.append('Authorization', `Bearer ${token}`),
  });

  return next(authedReq);
}
```

Two immutability layers are stacked here, and it's worth separating them:

1. **`req.clone({...})`** produces a *new* `HttpRequest` with the given overrides merged in; the original `req` is untouched. You pass the clone onward — `next(authedReq)`, not `next(req)`.
2. **`req.headers.append(...)`** itself returns a *new* `HttpHeaders` instance rather than mutating the existing headers collection. `HttpHeaders` is immutable the same way `HttpRequest` is — every mutating-sounding method (`append`, `set`, `delete`) actually returns a fresh object.

Get in the habit of reading `.clone({...})` calls as "build a new request that is exactly like this one except for what I list here," never as "edit this request." That mental model is the single highest-leverage fix for the most common interceptor bug there is: writing an interceptor that appears to run (breakpoints hit, logs print) but has zero observable effect on the actual outgoing request, because the mutation landed on a value that was thrown away.

### The chain, in order, with a short-circuit

An interceptor chain is exactly what the airport-kiosk analogy suggests: a sequence of checkpoints, each one wrapping the next, terminating at the actual network call. A typical production chain might be: attach the auth header, log the request, retry on transient failure, then finally hand off to the backend that actually talks to the network.

```mermaid
flowchart TD
    A["Component calls http.get(url)"] --> B["authInterceptor<br/>attach Authorization header"]
    B --> C["loggingInterceptor<br/>log method + url"]
    C --> D["retryInterceptor<br/>retry on 5xx / network error"]
    D --> E["FetchBackend<br/>(default in v22)<br/>actual network call"]

    E -->|"2xx response"| F["Response flows back up<br/>through retry, logging, auth"]
    E -->|"401 Unauthorized"| G{"authInterceptor's<br/>catchError sees 401"}
    G -->|"refresh succeeds"| H["Replay original request<br/>with new token"]
    G -->|"refresh fails"| I["Short-circuit:<br/>propagate error, redirect to login"]
    E -->|"5xx / network error"| J{"retryInterceptor"}
    J -->|"retries exhausted"| F
    J -->|"retry succeeds"| F

    F --> K["Component receives response"]
    I --> K
```

Two things to notice in that diagram. First, the request travels **down** the chain in array order (auth, then logging, then retry, then the backend) but the response travels **back up** in reverse order — the last interceptor to touch the outgoing request is the first to see the incoming response. Second, a 401 doesn't have to propagate all the way back to the component as a raw error — the auth interceptor is exactly the place positioned to intercept it, attempt a fix (refresh the token), and either replay the request transparently or short-circuit the whole chain with a redirect. The component that originally called `http.get()` never needs to know a refresh happened at all, unless it fails.

### The real JWT story: single-flight refresh

Here's the problem a naive 401 handler creates. Imagine a dashboard page fires off ten parallel requests on load — one for the user profile, one for notifications, one for each of eight widgets. If the access token expired one second before the page loaded, all ten requests come back `401` at roughly the same instant. A naive interceptor that says "on 401, refresh the token, then retry" will fire **ten separate refresh calls**, racing each other, likely invalidating each other's refresh tokens or at minimum hammering the auth server for one logical event.

The fix is a **single-flight** pattern: the first 401 to arrive starts the refresh and remembers that a refresh is in progress; every 401 that arrives while a refresh is already in flight *waits on that same in-progress call* instead of starting its own. When the shared refresh resolves, every waiting request replays itself with the new token. If the shared refresh fails, every waiting request fails together and the app redirects to login exactly once — not once per stalled request.

```mermaid
sequenceDiagram
    participant R1 as Request A
    participant R2 as Request B
    participant R3 as Request C
    participant AI as authInterceptor<br/>(shared refresh state)
    participant Auth as Auth server

    R1->>AI: 401 Unauthorized
    Note over AI: No refresh in flight.<br/>Start one, mark "refreshing".
    AI->>Auth: POST /refresh (refresh token)
    R2->>AI: 401 Unauthorized
    Note over AI: Refresh already in flight.<br/>Queue Request B, don't call refresh again.
    R3->>AI: 401 Unauthorized
    Note over AI: Same — queue Request C.

    Auth-->>AI: New access token
    Note over AI: Refresh resolved.<br/>Clear "refreshing" state.
    AI-->>R1: Replay original request with new token
    AI-->>R2: Replay queued request with new token
    AI-->>R3: Replay queued request with new token
```

And the failure branch — the runner comes back empty-handed:

```mermaid
sequenceDiagram
    participant R1 as Request A
    participant R2 as Request B
    participant AI as authInterceptor
    participant Auth as Auth server
    participant Router as Router

    R1->>AI: 401 Unauthorized
    Note over AI: Start refresh, mark "refreshing".
    AI->>Auth: POST /refresh (refresh token)
    R2->>AI: 401 Unauthorized
    Note over AI: Refresh in flight, queue Request B.

    Auth-->>AI: Refresh fails, e.g. refresh token itself expired
    Note over AI: Clear "refreshing" state.<br/>Do not retry individually.
    AI-->>R1: Propagate error
    AI-->>R2: Propagate error
    AI->>Router: Navigate to /login, once
```

The mechanism that makes "queue Request B instead of starting a second refresh" possible is an RxJS **shared observable** for the in-progress refresh call. The rough shape:

```ts
import { catchError, filter, switchMap, take, throwError } from 'rxjs';
import { BehaviorSubject, Observable } from 'rxjs';
import { inject } from '@angular/core';
import {
  HttpErrorResponse,
  HttpRequest,
  HttpHandlerFn,
} from '@angular/common/http';

// module-level (or service-level) shared state — this is what makes it single-flight
let refreshInFlight$: Observable<string> | null = null;

function attachToken(req: HttpRequest<unknown>, token: string) {
  return req.clone({
    headers: req.headers.append('Authorization', `Bearer ${token}`),
  });
}

export function authInterceptor(req: HttpRequest<unknown>, next: HttpHandlerFn) {
  const auth = inject(AuthService);
  const router = inject(Router);

  const token = auth.accessToken();
  const authedReq = token ? attachToken(req, token) : req;

  return next(authedReq).pipe(
    catchError((err: unknown) => {
      if (!(err instanceof HttpErrorResponse) || err.status !== 401) {
        return throwError(() => err);
      }

      // Start the shared refresh only if one isn't already in flight.
      if (!refreshInFlight$) {
        refreshInFlight$ = auth.refreshToken().pipe(
          // share the single call's result with every queued 401
          // (a multicasting operator belongs here in a real implementation)
        );
      }

      return refreshInFlight$.pipe(
        take(1),
        switchMap((newToken) => next(attachToken(req, newToken))),
        catchError((refreshErr) => {
          refreshInFlight$ = null;
          router.navigate(['/login']);
          return throwError(() => refreshErr);
        })
      );
    })
  );
}
```

The load-bearing detail is `refreshInFlight$` living **outside** the function body — at module scope or on an injectable service — so that every concurrent invocation of `authInterceptor` for every stalled request reads and writes the *same* variable. That's what turns "ten 401s" into "one refresh call, ten replays." A refresh observable also needs to be reset (set back to `null`) once it settles, whether it succeeds or fails, so the *next* legitimate expiry starts a fresh refresh rather than replaying a stale, already-resolved one. The comment about "a multicasting operator belongs here" is deliberately left as a pointer rather than a specific operator name — which RxJS operator best shares one in-flight call across multiple late subscribers is exactly the kind of interop concern the RxJS lesson earlier in this ladder covers in depth, and naming the wrong one here would be worse than leaving it as an exercise.

### The two version tells

Two small facts separate a v22-accurate interceptor setup from one written for an older Angular and never updated:

**`FetchBackend` is the default now, so don't add `withFetch()`.** Older guides tell you to opt into the Fetch API backend by adding `withFetch()` to your `provideHttpClient(...)` call, because HttpClient used to default to `XMLHttpRequest` under the hood. As of v22, `FetchBackend` **is** the default — `withFetch()` still exists but is deprecated precisely because it's now redundant. If you see it in a snippet you're copying, drop it.

**`reportProgress` is deprecated — it split into two flags.** The old single `reportProgress: true` option on a request told HttpClient to emit progress events, conflating upload and download progress under one switch. In v22, that option is deprecated in favor of two separate flags — **`reportDownloadProgress`** and **`reportUploadProgress`** — so you can opt into tracking one direction without paying for events on the other. If a request only needs upload-progress events (a file-upload progress bar, say), the split flag lets you ask for exactly that instead of the old all-or-nothing switch.

Neither of these changes the interceptor story itself — they're configuration details on how requests are constructed and how the backend executes them — but they're the fastest way to tell whether a piece of HttpClient code in front of you (or that you're about to write) is current.

### Contrast with the legacy class-based interceptor

Code written against older Angular versions uses a different shape entirely: a class implementing an `HttpInterceptor` interface, with an `intercept(req, next)` method, registered as a multi-provider token in an NgModule. You'll meet this in existing codebases, so it's worth recognizing on sight even though it's not what you'd write today:

```ts
// Legacy shape — recognize it, don't write new code this way
@Injectable()
class AuthInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<unknown>, next: HttpHandler): Observable<HttpEvent<unknown>> {
    const authedReq = req.clone({
      headers: req.headers.append('Authorization', `Bearer ${this.getToken()}`),
    });
    return next.handle(authedReq);
  }
}
```

The differences that matter when you're reading old code: `next` is an **object** with a `.handle()` method rather than a plain **function** you call directly; the interceptor is a **class** you instantiate via DI and register with `HTTP_INTERCEPTORS` as a multi-provider, rather than a function passed into `withInterceptors([...])`; and the class carries its dependencies as constructor-injected fields rather than calling `inject()` inline. The underlying request-immutability rule — clone, never mutate — is identical in both eras, because it's a property of `HttpRequest` itself, not of which interceptor style is wrapping it.

---

## The workflow (copy this)

1. **Register HttpClient with the interceptor array**, in the order you want the chain to run:
   ```ts
   provideHttpClient(withInterceptors([authInterceptor, loggingInterceptor]))
   ```
   Put the auth interceptor first (outermost) if you want it to see every request before anything else touches it, and to see the final response last, closest to how the component receives it.

2. **Write the interceptor as a plain function** matching the exact signature `(req, next) => Observable<HttpEvent<unknown>>`. Call `inject()` at the top for any services you need — never accept them as constructor parameters, there's no constructor.

3. **Never touch `req` or `req.headers` directly.** Every change goes through `req.clone({...})`, and every header change goes through `req.headers.append(...)` / `.set(...)`, each producing a new value you thread through the clone.

4. **Attach the token unconditionally on the way out.** Don't try to special-case which requests need auth inside the interceptor unless you have a real reason (a public endpoint, say) — keep the happy path simple: if a token exists, attach it.

5. **Catch 401 specifically**, using `catchError` on what `next(req)` returns, and check `err instanceof HttpErrorResponse && err.status === 401` before doing anything refresh-related — other error codes should pass straight through.

6. **Guard the refresh call with shared, module-scoped (or service-scoped) state.** Before starting a new refresh call, check whether one is already in flight; if so, subscribe to *that* one instead of starting a second. This is the single-flight guarantee — it is the difference between a correct interceptor and one that quietly DDoSes your own auth server on every token expiry.

7. **Replay the original request with the new token** once refresh resolves, using `switchMap` back into `next(attachToken(req, newToken))`. Reset the shared in-flight state so the next expiry starts fresh.

8. **On refresh failure, redirect once and propagate the error.** Clear the shared state, call `router.navigate(['/login'])` exactly one time regardless of how many queued requests are failing simultaneously, and let each queued request's own subscriber see the error so calling code can respond (show a message, stop a spinner) rather than hanging forever.

9. **Confirm the two version tells in your provider setup**: no `withFetch()` anywhere (it's redundant, `FetchBackend` is already the default), and any progress-tracking request uses `reportDownloadProgress` / `reportUploadProgress`, not the deprecated combined `reportProgress`.

---

## Produce the artifact

Build a small interceptor module with three files:

- **`auth.interceptor.ts`** — the functional interceptor from this lesson: attach-token on the way out, catch 401, single-flight refresh, replay, redirect-once on failure. Use real `inject()` calls against whatever minimal `AuthService` shape you sketch (an `accessToken()` signal and a `refreshToken()` method returning an `Observable<string>` is enough).
- **`logging.interceptor.ts`** — a second interceptor that just logs method, URL, and status on the way through, placed **after** the auth interceptor in the array. This exists purely so you can prove chain ordering to yourself.
- **`app.config.ts`** (or wherever you call `provideHttpClient`) — wire both interceptors in via `withInterceptors([authInterceptor, loggingInterceptor])`.

Then write a short scratch test — a fake backend or a mocked `HttpTestingController`-style setup is fine conceptually even if you don't wire up full test infrastructure — that fires three simultaneous requests, has all three come back `401`, and asserts (by counting calls, or just by console output) that exactly **one** call reached your mock refresh endpoint and all three original requests were replayed successfully afterward. That single assertion — one refresh call, not three — is the artifact that proves you actually built single-flight refresh and not just "refresh on 401."

---

## Pitfalls

### Pitfall 1: Mutating `req.headers` directly and wondering why auth never attaches

**Symptom:** You write something like reaching into `req.headers` and calling a setter as if it mutates in place, the interceptor runs (you can confirm with a log or breakpoint), but the request that hits the network in DevTools has no `Authorization` header at all.

**Fix:** `HttpHeaders` methods return new instances; they don't mutate. Always capture the return value and feed it into `req.clone({ headers: <the new value> })`, and always use the cloned request — never the original `req` — when calling `next(...)`.

### Pitfall 2: Passing the original `req` to `next()` after cloning

**Symptom:** You correctly build `const authedReq = req.clone({...})`, but then write `return next(req)` instead of `return next(authedReq)` — an easy typo when the two variable names are similar. The clone was built for nothing; the original, unmodified request goes out.

**Fix:** Name the clone something distinctly different from `req` (`authedReq`, `withAuthHeader`, whatever reads clearly), and make it a habit to re-read the line that calls `next(...)` specifically checking which variable it references.

### Pitfall 3: Starting a new refresh call for every concurrent 401

**Symptom:** A page that fires several requests in parallel, hitting an expired token, results in multiple simultaneous calls to your refresh endpoint — visible in the network tab as a burst of `/refresh` calls instead of one. In the worst case, refresh tokens that are single-use get invalidated by the second call before the first one's response even lands, and *every* request in the burst fails.

**Fix:** Hold the in-progress refresh `Observable` in module-level or service-level shared state, check it before starting a new refresh, and have every concurrent 401 subscribe to the same shared observable rather than calling the refresh endpoint itself.

### Pitfall 4: Forgetting to clear the shared refresh state after it resolves

**Symptom:** The first token expiry refreshes correctly, but every subsequent 401 for the rest of the session replays against the *same, now-stale* refresh result instead of triggering a new refresh — because the shared "in flight" reference was never reset to `null` (or equivalent) once the call settled.

**Fix:** Reset the shared state in both the success and failure paths of the refresh call, not just on failure. Treat "a refresh happened and finished" as the trigger to clear the flag, regardless of which way it finished.

### Pitfall 5: Redirecting to login once per queued request instead of once total

**Symptom:** A failed refresh with several queued requests results in multiple `router.navigate(['/login'])` calls firing in the same tick, which is at best redundant and at worst causes visible navigation flicker or duplicate side effects (analytics events, toasts) tied to the redirect.

**Fix:** Gate the redirect the same way you gated the refresh call itself — trigger it once, at the point where the shared refresh observable errors, not inside each individual queued request's own error handler. Each queued request should still propagate its own error to its own caller; only the navigation itself needs to be singular.

### Pitfall 6: Copying `withFetch()` from an older snippet

**Symptom:** A `provideHttpClient(withFetch(), withInterceptors([...]))` call that looks correct and doesn't error, but carries a deprecated, redundant option that a v22-aware reviewer will flag immediately.

**Fix:** Drop `withFetch()`. `FetchBackend` is the default in v22; the function that used to opt into it has nothing left to do.

### Pitfall 7: Using the deprecated combined `reportProgress` flag

**Symptom:** A file-upload feature sets `reportProgress: true` on a request expecting upload progress events, following a pattern from older documentation, and it technically still works but is flagged as deprecated in current tooling or docs.

**Fix:** Use `reportUploadProgress` (or `reportDownloadProgress`, for the download direction) instead of the combined flag, and only enable the direction you actually need events for.

### Pitfall 8: Treating every non-2xx response as a 401 refresh trigger

**Symptom:** The interceptor's `catchError` block runs refresh logic on any error at all — a 500, a network timeout, a validation 400 — because the status check was written loosely or omitted, silently swallowing unrelated failures behind an irrelevant refresh attempt.

**Fix:** Explicitly check `err instanceof HttpErrorResponse && err.status === 401` before doing anything refresh-related, and re-throw (`throwError(() => err)`) for every other case so unrelated errors reach the calling code unmodified.

---

## Terms used

**Functional interceptor**
A plain function matching the signature `(req: HttpRequest<unknown>, next: HttpHandlerFn) => Observable<HttpEvent<unknown>>`, registered via `provideHttpClient(withInterceptors([...]))`. The current idiom, replacing the older class-based `HttpInterceptor` pattern.

**`HttpHandlerFn`**
The type of the `next` parameter passed into a functional interceptor — a function you call with a request (original or cloned) to continue the chain, returning an `Observable<HttpEvent<unknown>>`.

**Request immutability**
The property that `HttpRequest` (and `HttpHeaders`) instances cannot be changed in place. Every apparent mutation — `req.clone({...})`, `req.headers.append(...)` — returns a new instance instead; the original is left untouched.

**Single-flight refresh**
A concurrency pattern where multiple simultaneous triggers for the same operation (here, a token refresh) share one in-progress call rather than each starting its own. Implemented by holding the in-progress `Observable` in shared state and having later callers subscribe to it instead of re-invoking the operation.

**`FetchBackend`**
The `HttpClient` backend implementation built on the browser Fetch API. Default as of v22, which is why the option that used to opt into it, `withFetch()`, is now deprecated as redundant.

**`reportDownloadProgress` / `reportUploadProgress`**
The two request options that replaced the deprecated combined `reportProgress` flag in v22, letting a request opt into progress events for one direction (download or upload) independently of the other.

**Legacy class-based `HttpInterceptor`**
The older interceptor pattern: a class implementing `intercept(req, next: HttpHandler): Observable<HttpEvent<unknown>>`, registered via the `HTTP_INTERCEPTORS` multi-provider token in an NgModule. Still found in existing codebases; not the idiom to write new code in.

**`HttpErrorResponse`**
The error type an HTTP request's observable emits when the server responds with a non-2xx status (or the request fails outright). Carries a `.status` field, which is what a JWT interceptor checks for `401` before attempting a refresh.

---

## Going deeper

- Trace what happens if the refresh endpoint itself is protected by the same interceptor chain — would your `authInterceptor` try to attach an (expired) access token to its own refresh call, or intercept its own 401? Sketch how you'd exclude the refresh request from the auth-attach step (a URL check, a custom request context, or a separate `HttpClient` instance configured without the interceptor) before writing any code, and think through which approach keeps the interceptor itself simplest.
- The single-flight pattern in this lesson is a general concurrency shape, not something specific to JWTs — the same "first caller starts it, everyone else rides along" structure shows up anywhere a shared resource needs de-duplicated concurrent access. Notice the shape so you recognize it outside of auth code too.
- This lesson deliberately left the exact RxJS operator for sharing one in-flight observable across multiple subscribers unnamed, pointing back to the interop lesson earlier in the ladder. Go build the single-flight refresh interceptor for real, choose an operator, and verify with a test (as in "Produce the artifact") that it actually produces one shared call rather than one call per subscriber — some operators that look like they'd share a call don't, if used incorrectly.
- Compare this lesson's JWT flow against how a guard (an earlier lesson in this ladder) might independently check token validity before a route even loads. Where should "is this token still good" live — only in the interceptor reacting to a real 401, only in a guard checking proactively, or both? There's a real tradeoff between reacting to the server's authoritative answer versus guessing client-side ahead of time, and it's worth having an opinion on before you build a production auth flow.

---

**See also:** [concepts](../concepts.md) · [L04 — Dependency Injection and the Injector Tree](./L04-di-and-the-injector-tree.md) · [L05 — RxJS as the Ambient Idiom, and Signal Interop](./L05-rxjs-idiom-and-signal-interop.md) · [L07 — Routing, Guards, and Lazy Boundaries](./L07-routing-guards-lazy-boundaries.md)
