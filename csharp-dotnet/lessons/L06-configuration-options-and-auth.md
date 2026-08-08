# L06 — Configuration, Options, and Auth
> **From hardcoded to hardened**: Wire strongly-typed validated options from layered config, then secure endpoints with bearer authentication and policy-based authorization.

**Tier:** Advanced  ·  **Lesson handle:** Wire strongly-typed validated options bound from layered config, then secure endpoints with both authentication (a bearer scheme) and policy-based authorization, demonstrating a request that authenticates but is denied by policy.

---

## Intuition

Imagine a hospital. Two separate desks sit at the entrance.

The first desk is **security**. They check your ID badge: "Are you who you say you are? Is this badge real and not expired?" If your badge is fake, you don't get past this desk. If your badge is real but for the wrong hospital, you don't get past this desk. The guard at this desk does not care what you came to do — only who you are.

The second desk is **patient services**. They look up your name in the system: "You are who you say you are, but are you allowed to do what you're asking? Are you a surgeon cleared for the operating wing? Are you a visitor cleared only for the lobby?" A real, valid badge can still get you denied here because the role attached to your badge does not match the clearance required for the zone.

That two-desk model is the entire conceptual foundation of ASP.NET Core security:

- **Authentication** = the security desk. It establishes *who* you are by validating a credential (a JWT, a cookie, an API key). It populates `HttpContext.User` with claims about your identity.
- **Authorization** = patient services. It reads `HttpContext.User` and decides whether *what you want to do* matches *what you are permitted to do*, based on policies, roles, or claims.

These are deliberately separate systems. A request can authenticate perfectly and still be forbidden. A request that fails authentication never even reaches authorization. Understanding this order — and keeping the two concepts distinct in your mind — is the unlock for this whole lesson.

Now add configuration. Before the hospital opens for the day, someone sets the rules: how long badges are valid, which wings are restricted, which authorities are trusted to issue badges. These rules live in files and environment variables — not in the source code. The **options pattern** is how your application reads those rules at startup, validates them, and serves them to any component that needs them, without coupling your services to `IConfiguration` directly.

---

## What's Actually Happening

### The Configuration System

ASP.NET Core's configuration is a **layered key-value store**. When `WebApplication.CreateBuilder` runs, it stacks providers in order, and later providers win over earlier ones:

1. `appsettings.json` — base values, committed to source control
2. `appsettings.{Environment}.json` — environment overrides (`Development`, `Staging`, `Production`)
3. Environment variables — deployment-time overrides, readable by ops without touching files
4. Command-line arguments — useful for one-off overrides
5. User Secrets (development only) — local secrets that never touch source control

The providers are merged into a single flat namespace using `:` as the hierarchy separator. A key named `Jwt:Issuer` in JSON maps to the environment variable `Jwt__Issuer` (double underscore, because single colons are not valid in many shell environments). This is not a coincidence — the framework normalizes them.

`IConfiguration` is the raw interface. You can call `config["Jwt:Issuer"]` and get a string back. That works, but it has no type safety, no validation, and no reload behavior. The options pattern fixes all three.

### The Options Pattern

The options pattern binds a section of `IConfiguration` to a strongly-typed POCO class. The framework does the binding, the validation, and the lifetime management. Three interfaces, three behaviors:

| Interface | Snapshot behavior | Reload support | When to use |
|---|---|---|---|
| `IOptions<T>` | Reads once at first access, never refreshes | No | Singleton-lifetime services, startup config |
| `IOptionsSnapshot<T>` | Re-reads per request | Yes (within a request) | Scoped services that should see config changes mid-process |
| `IOptionsMonitor<T>` | Reflects the latest value immediately | Yes, continuously | Background services, anything that needs live config |

The validation hook matters as much as the binding. You can annotate your options class with Data Annotations and call `.ValidateDataAnnotations()`, or you can implement `IValidateOptions<T>` for complex cross-field rules. Either way, the framework can validate your configuration at startup — before a single request is served — using `.ValidateOnStart()`. This catches missing or malformed secrets before they cause a runtime failure twenty minutes into a deployment.

### JWT Bearer Authentication

JSON Web Tokens (JWTs) are the dominant bearer scheme for API authentication. A JWT is a base64-encoded, cryptographically signed envelope containing **claims** — name/value pairs describing the bearer: their subject ID, their roles, when the token expires, and who issued it.

When a client sends `Authorization: Bearer <token>`, the ASP.NET Core JWT bearer middleware:

1. Extracts the token string from the header.
2. Validates the signature against the configured signing key (symmetric HMAC or asymmetric RSA/ECDSA).
3. Validates the issuer (`iss` claim) against `ValidIssuer`.
4. Validates the audience (`aud` claim) against `ValidAudience`.
5. Validates the expiry (`exp` claim) against the current UTC time plus an optional clock skew.
6. If all checks pass, builds a `ClaimsPrincipal` from the token's claims and sets it on `HttpContext.User`.
7. If any check fails, the middleware short-circuits with a `401 Unauthorized` — but only if the endpoint requires authentication.

Note that step 7 says "only if the endpoint requires authentication." The middleware itself does not enforce anything — it only identifies the user. Enforcement is authorization's job.

```mermaid
sequenceDiagram
    participant C as Client
    participant M as JWT Bearer Middleware

    C->>M: Authorization: Bearer token
    M->>M: Validate signature
    M->>M: Validate issuer (iss)
    M->>M: Validate audience (aud)
    M->>M: Validate expiry (exp, clock skew)
    alt all checks pass
        M->>M: Build ClaimsPrincipal from claims
        M-->>C: HttpContext.User set, request continues
    else any check fails
        M-->>C: 401 Unauthorized, only if endpoint requires auth
    end
```
*The middleware only identifies the caller — it never decides whether they're allowed to proceed.*

### Policy-Based Authorization

The `[Authorize]` attribute, `RequireAuthorization()`, or `.RequireAuthorization("PolicyName")` are gates that trigger the authorization system. When a request reaches such a gate:

1. The authorization middleware asks: does `HttpContext.User.Identity.IsAuthenticated` equal true? If not, return 401.
2. The middleware evaluates every requirement in the named policy (or the default policy). Each requirement is checked by a handler.
3. If every requirement is satisfied, the request proceeds. If any requirement fails, the response is 403 Forbidden (not 401 — because the user *is* authenticated, they just lack permission).

The 401 vs 403 distinction is the clearest demonstration that authentication and authorization are separate. A 401 means "I don't know who you are." A 403 means "I know exactly who you are, and the answer is no."

```mermaid
flowchart TD
    A["Request reaches an [Authorize] gate"] --> B{"Is HttpContext.User authenticated?"}
    B -- No --> C[401 Unauthorized]
    B -- Yes --> D["Evaluate each requirement in the named policy"]
    D --> E{"All requirements satisfied?"}
    E -- Yes --> F[Request proceeds]
    E -- No --> G[403 Forbidden]
```
*Authentication only gets you past the first gate — the policy check happens after, and can still say no.*

Policies are registered at startup, named, and composed from requirements:

```csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("SeniorOnly", policy =>
        policy.RequireAuthenticatedUser()
              .RequireClaim("department", "engineering")
              .Requirements.Add(new MinimumTenureRequirement(years: 3)));
});
```

A `MinimumTenureRequirement` is just a marker class. Its handler — a class inheriting `AuthorizationHandler<MinimumTenureRequirement>` — reads claims from the user principal and calls `context.Succeed(requirement)` or `context.Fail()`.

---

## The Workflow (copy this)

This procedure builds a single ASP.NET Core Web API project that demonstrates:
- Layered config with a strongly-typed, validated options class
- JWT bearer authentication
- Two endpoints: one open, one requiring a policy that authenticates but can still deny

**Prerequisites:** .NET SDK installed, familiarity with L05's middleware and DI concepts.

### Step 1 — Create the project

```bash
dotnet new webapi -n SecureApi --use-minimal-apis
cd SecureApi
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
dotnet add package System.IdentityModel.Tokens.Jwt
```

The `JwtBearer` package is the middleware that validates bearer tokens. `System.IdentityModel.Tokens.Jwt` is the token library used to issue tokens in your dev endpoint.

### Step 2 — Define a strongly-typed options class

Create `Options/JwtOptions.cs`:

```csharp
using System.ComponentModel.DataAnnotations;

namespace SecureApi.Options;

public sealed class JwtOptions
{
    public const string SectionName = "Jwt";

    [Required]
    public string Issuer { get; init; } = string.Empty;

    [Required]
    public string Audience { get; init; } = string.Empty;

    [Required, MinLength(32)]
    public string SigningKey { get; init; } = string.Empty;

    public int TokenLifetimeMinutes { get; init; } = 60;
}
```

`init`-only setters mean the object is effectively immutable after binding. `[Required]` and `[MinLength]` are Data Annotations that the framework's validation step will enforce. The `MinLength(32)` on the signing key is a meaningful security floor — a key shorter than 256 bits breaks HMAC-SHA256's security guarantees.

### Step 3 — Configure appsettings files

`appsettings.json` (committed, no secrets):

```json
{
  "Jwt": {
    "Issuer": "https://secureapi.example.com",
    "Audience": "secureapi-clients",
    "TokenLifetimeMinutes": 60
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  }
}
```

`appsettings.Development.json` (committed, development overrides only):

```json
{
  "Jwt": {
    "TokenLifetimeMinutes": 1440
  }
}
```

The signing key is a secret. In development, put it in User Secrets:

```bash
dotnet user-secrets init
dotnet user-secrets set "Jwt:SigningKey" "dev-only-key-replace-in-production-minimum-32-chars"
```

In production, provide it via an environment variable:

```
Jwt__SigningKey=<your-production-secret>
```

This pattern — non-secret base values in JSON, secrets outside source control — is the rule for all real projects.

### Step 4 — Register options and authentication in Program.cs

```csharp
using System.Text;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;
using SecureApi.Options;

var builder = WebApplication.CreateBuilder(args);

// --- Options ---
builder.Services
    .AddOptions<JwtOptions>()
    .BindConfiguration(JwtOptions.SectionName)
    .ValidateDataAnnotations()
    .ValidateOnStart();                    // fail fast — crash at startup, not mid-request

// --- Authentication ---
builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        var jwtSection = builder.Configuration.GetSection(JwtOptions.SectionName);
        var signingKey  = jwtSection["SigningKey"]
            ?? throw new InvalidOperationException("Jwt:SigningKey is required");

        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer           = true,
            ValidIssuer              = jwtSection["Issuer"],
            ValidateAudience         = true,
            ValidAudience            = jwtSection["Audience"],
            ValidateLifetime         = true,
            ValidateIssuerSigningKey = true,
            IssuerSigningKey         = new SymmetricSecurityKey(
                                           Encoding.UTF8.GetBytes(signingKey)),
            ClockSkew                = TimeSpan.FromSeconds(30),
        };
    });

// --- Authorization ---
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("EngineeringOnly", policy =>
        policy.RequireAuthenticatedUser()
              .RequireClaim("department", "engineering"));
});

var app = builder.Build();

// Middleware order matters — authentication must precede authorization
app.UseAuthentication();
app.UseAuthorization();

// Endpoints defined below
app.MapGet("/health", () => "OK");   // open — no auth required

app.MapGet("/profile", (HttpContext ctx) =>
{
    var name = ctx.User.FindFirst("sub")?.Value ?? "unknown";
    return Results.Ok(new { subject = name });
}).RequireAuthorization();            // any authenticated user

app.MapGet("/engineering-dashboard", () =>
    Results.Ok(new { data = "secret engineering metrics" })
).RequireAuthorization("EngineeringOnly");  // must have department=engineering claim

// Dev-only token issuer — never ship this in production
app.MapPost("/dev/token", (IOptions<JwtOptions> opts, TokenRequest req) =>
{
    var o = opts.Value;
    var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(o.SigningKey));
    var creds = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);

    var claims = new List<Claim>
    {
        new Claim("sub", req.Subject),
        new Claim("department", req.Department),
    };

    var token = new JwtSecurityToken(
        issuer:             o.Issuer,
        audience:           o.Audience,
        claims:             claims,
        expires:            DateTime.UtcNow.AddMinutes(o.TokenLifetimeMinutes),
        signingCredentials: creds);

    return Results.Ok(new { token = new JwtSecurityTokenHandler().WriteToken(token) });
});

app.Run();

record TokenRequest(string Subject, string Department);
```

Add the missing `using` at the top:

```csharp
using System.Security.Claims;
using Microsoft.Extensions.Options;
```

### Step 5 — Exercise the three cases

Run the API: `dotnet run`

**Case A: Unauthenticated request to a protected endpoint (401)**

```bash
curl -i http://localhost:5000/profile
# HTTP/1.1 401 Unauthorized
```

The security desk turned you away — no badge.

**Case B: Authenticated but wrong department (403)**

```bash
# Get a token for a marketing user
TOKEN=$(curl -s -X POST http://localhost:5000/dev/token \
  -H "Content-Type: application/json" \
  -d '{"subject":"alice","department":"marketing"}' | jq -r .token)

curl -i http://localhost:5000/engineering-dashboard \
  -H "Authorization: Bearer $TOKEN"
# HTTP/1.1 403 Forbidden
```

Alice has a valid badge. The security desk let her in. Patient services checked her clearance and said no.

**Case C: Authenticated and authorized (200)**

```bash
TOKEN=$(curl -s -X POST http://localhost:5000/dev/token \
  -H "Content-Type: application/json" \
  -d '{"subject":"bob","department":"engineering"}' | jq -r .token)

curl -i http://localhost:5000/engineering-dashboard \
  -H "Authorization: Bearer $TOKEN"
# HTTP/1.1 200 OK  {"data":"secret engineering metrics"}
```

Bob passes both desks. This three-case demonstration is the artifact. It proves that authentication and authorization are separate systems with distinct failure modes.

```mermaid
sequenceDiagram
    participant Client
    participant Auth as Authentication (security desk)
    participant Authz as Authorization (patient services)

    Note over Client,Authz: Case A, no token
    Client->>Auth: GET /profile, no token
    Auth-->>Client: 401 Unauthorized

    Note over Client,Authz: Case B, valid token, wrong department
    Client->>Auth: GET /engineering-dashboard, Bearer token (department=marketing)
    Auth->>Authz: ClaimsPrincipal established
    Authz-->>Client: 403 Forbidden

    Note over Client,Authz: Case C, valid token, correct department
    Client->>Auth: GET /engineering-dashboard, Bearer token (department=engineering)
    Auth->>Authz: ClaimsPrincipal established
    Authz-->>Client: 200 OK
```
*Same two desks, three outcomes — the badge alone never decides the last two cases.*

**Case D: Validate startup validation**

Temporarily set `Jwt:SigningKey` to an empty string (or remove it from User Secrets) and run the app. It should crash at startup with a validation error before serving a single request. That is `ValidateOnStart()` doing its job. Restore the key and confirm the app starts again.

---

## Produce the Artifact

The deliverable for this lesson is a running API that produces all four of the following observable behaviors:

1. `GET /health` returns 200 with no token.
2. `GET /profile` returns 401 with no token, 200 with any valid token.
3. `GET /engineering-dashboard` returns 401 with no token, 403 with a valid token that has `department=marketing`, and 200 with a valid token that has `department=engineering`.
4. Starting the app with `Jwt:SigningKey` absent or too short crashes at startup with a descriptive validation error.

Document the four cases in a `ARTIFACT.md` file in the project root, pasting the actual curl commands and observed HTTP status codes. This forces you to run the code rather than merely read it.

The skeleton above is complete enough to run. Extend it by:

- Adding a second policy that requires both `department=engineering` AND a custom claim like `clearance=top` — observe that a department=engineering user without the clearance claim gets a 403.
- Replacing `IOptions<JwtOptions>` with `IOptionsMonitor<JwtOptions>` in a background service and observing that it re-reads config without a restart (change `TokenLifetimeMinutes` in appsettings while the app runs).

---

## Pitfalls

### Pitfall 1: Calling `.AddAuthorization()` without `.AddAuthentication()`

**Symptom:** All endpoints return 403 even when you send a valid token. `HttpContext.User.Identity.IsAuthenticated` is always false.

**Why it happens:** `.AddAuthorization()` enforces who can access what, but it reads from `HttpContext.User`. If you never registered an authentication scheme or forgot `.UseAuthentication()` in the middleware pipeline, no handler ever populates that user. The authorization middleware sees an anonymous principal and returns 403 (or 401, depending on how `ForbidAsync`/`ChallengeAsync` is routed).

**Fix:** Always register authentication *and* add `.UseAuthentication()` *before* `.UseAuthorization()`. The middleware order is load-bearing; reversing it means the user is not yet identified when authorization checks run.

### Pitfall 2: Putting secrets in appsettings.json

**Symptom:** The app works fine, then your signing key appears in a public GitHub repository.

**Why it happens:** `appsettings.json` is part of the project and typically committed. Anything put there is a secret committed to source control.

**Fix:** Signing keys, connection strings with passwords, API keys — all belong in User Secrets (development) or environment variables / secret managers (production). The `[Required]` annotation plus `ValidateOnStart()` ensures the app crashes loudly when a secret is missing rather than silently using an empty string.

### Pitfall 3: Using `IOptions<T>` in a scoped or transient service that needs live config

**Symptom:** You update `appsettings.json` at runtime (or rotate a secret via environment variable), but the application keeps using the old value until it restarts.

**Why it happens:** `IOptions<T>` is registered as a singleton effectively — it reads once and caches. Scoped services that inject `IOptions<T>` never see updated values.

**Fix:** For scoped services (request handlers), inject `IOptionsSnapshot<T>`. For singleton/background services, inject `IOptionsMonitor<T>` and use `.CurrentValue` or subscribe to `.OnChange(...)`. Pick the interface based on the *consumer's* lifetime, not on whether you want changes or not.

### Pitfall 4: Confusing 401 and 403 and handling them identically on the client

**Symptom:** Clients retry requests with a fresh token after receiving a 403, wasting round trips and confusing users.

**Why it happens:** Both 401 and 403 block access, so client-side code lumps them together as "auth error."

**Fix:** 401 means the client should re-authenticate (get a new token, prompt for login). 403 means the user is authenticated but lacks permission — getting a new token for the same user will not help. The client should surface a "you don't have access" message rather than triggering a re-auth flow. Design your error handling around this distinction explicitly.

### Pitfall 5: Not setting `ClockSkew` explicitly

**Symptom:** Tokens appear invalid immediately after issuance in distributed systems, or tokens remain valid for several minutes past their `exp` claim.

**Why it happens:** The default `ClockSkew` in `TokenValidationParameters` is five minutes, meaning a token is considered valid up to five minutes after its `exp` timestamp. In distributed systems with slightly inconsistent clocks, this is protective but can allow stale tokens longer than intended.

**Fix:** Set `ClockSkew` explicitly. A value between 30 seconds and 2 minutes is reasonable for most deployments. If your infrastructure uses NTP consistently, you can lower it. Document why you chose the value.

### Pitfall 6: Registering the options section by magic string in multiple places

**Symptom:** You rename the JSON section (`"Jwt"` → `"JwtAuth"`) and three things break in non-obvious ways because the magic string `"Jwt"` was scattered across `Program.cs`.

**Fix:** Define `public const string SectionName = "Jwt"` on the options class (as shown in the skeleton). All registration code references `JwtOptions.SectionName`. The rename is a one-line change.

### Pitfall 7: Forgetting `ValidateOnStart()` and discovering missing config in production

**Symptom:** The app deploys successfully (health check passes, process starts), then returns 500 errors the first time a token is validated because the signing key was never set in the production environment.

**Why it happens:** Without `ValidateOnStart()`, the framework validates options lazily — on first access. The startup health check never touches `JwtOptions`, so the deployment looks clean.

**Fix:** Always call `.ValidateOnStart()` for security-critical options. Combine it with a startup health check that hits a protected endpoint, or simply trust that `ValidateOnStart()` crashes the process before the load balancer routes traffic to it.

---

## Terms Used

**Authentication**
The process of verifying the identity of a request. In ASP.NET Core, this populates `HttpContext.User` with a `ClaimsPrincipal`. Authentication does not grant or deny access — it only establishes who is asking.

**Authorization**
The process of deciding whether an authenticated (or anonymous) principal is permitted to perform a requested action. Authorization reads `HttpContext.User` and evaluates policies, roles, or claim requirements. It produces Allow, Deny (403), or Challenge (401) outcomes.

**Bearer token**
A credential carried in the `Authorization: Bearer <value>` HTTP header. The server trusts whoever holds the token (the "bearer"), so tokens must be kept secret by the client and short-lived.

**JWT (JSON Web Token)**
A compact, URL-safe token format consisting of three base64-encoded sections: header (algorithm), payload (claims), and signature. The signature allows the server to verify the token was issued by a trusted authority without storing token state server-side.

**Claim**
A name/value pair asserted about a principal. Examples: `sub` (subject/user ID), `email`, `role`, `department`. Claims are the raw material that authorization policies evaluate.

**ClaimsPrincipal**
The ASP.NET Core runtime's representation of an authenticated user. Accessible as `HttpContext.User`. Contains one or more `ClaimsIdentity` objects (one per authentication scheme that succeeded).

**IConfiguration**
The raw configuration abstraction. Provides string-typed key-value access to merged configuration from all providers. Rarely injected directly into application services; prefer the options pattern.

**Options pattern**
The framework idiom for binding configuration sections to strongly-typed POCOs and injecting them via `IOptions<T>`, `IOptionsSnapshot<T>`, or `IOptionsMonitor<T>`.

**IOptions\<T\>**
Singleton-effectively options. Reads once, never refreshes. Suitable for values that are fixed for the lifetime of the process.

**IOptionsSnapshot\<T\>**
Scoped options. Re-evaluates from configuration at the start of each request scope. Suitable for web request handlers that should pick up config changes between requests.

**IOptionsMonitor\<T\>**
Live options. Reflects the current configuration value at every access and supports change notification callbacks. Suitable for background services or any code that must react to config changes without restarting.

**ValidateOnStart**
An options registration extension that forces validation of the options class at application startup rather than on first use. Causes the process to crash with a descriptive error if configuration is invalid, preventing a successful-looking deploy that fails at runtime.

**Data Annotations (on options)**
Attributes like `[Required]`, `[MinLength]`, `[Range]` applied to properties on an options class. When `.ValidateDataAnnotations()` is called during registration, the framework uses these to validate the bound values.

**User Secrets**
A .NET development tool that stores secret key-value pairs outside the project directory (typically in a per-user folder on the developer's machine). Secrets are merged into configuration at the `Development` environment level and are never committed to source control.

**Policy**
A named authorization rule, registered at startup, composed of one or more requirements. Endpoints reference policies by name. Using named policies instead of inline role checks centralizes authorization logic.

**Requirement (authorization)**
An interface marker (`IAuthorizationRequirement`) representing a condition that must be satisfied for a policy to succeed. Evaluated by a corresponding `AuthorizationHandler<TRequirement>`.

**401 Unauthorized**
HTTP status indicating the client is not authenticated. The client should re-authenticate (obtain a valid credential) and retry.

**403 Forbidden**
HTTP status indicating the client is authenticated but does not have permission to perform the requested action. Re-authentication will not help; the user lacks the necessary role or claim.

**Signing key**
A cryptographic secret used to produce and verify JWT signatures. For HMAC-SHA256 (symmetric), the same key signs and verifies. For RS256/ES256 (asymmetric), a private key signs and the corresponding public key verifies.

**Clock skew**
A tolerance window applied to JWT expiry validation to account for small differences between server clocks. The default in the framework's token validation is several minutes; setting it explicitly keeps the security boundary clear.

---

## Going Deeper

**The configuration providers worth knowing in detail:**

- Azure Key Vault provider and AWS Secrets Manager provider — the production answer to "where do secrets actually live?" Both integrate as first-class configuration providers.
- `IConfigurationRoot.GetDebugView()` — a diagnostic method that prints the full merged configuration with its source providers, invaluable for debugging "why is my setting wrong in production."

**Authorization beyond policies:**

- **Resource-based authorization** — when the authorization decision depends on the specific resource being accessed (e.g., "can this user edit *this* document?"). Requires injecting `IAuthorizationService` into your handlers and calling `AuthorizeAsync(user, resource, policyName)`.
- **`IAuthorizationMiddlewareResultHandler`** — for customizing the HTTP response shape on 401/403, which matters if your API returns problem details or structured JSON errors.

**Token issuance in production:**

The dev token endpoint in this lesson would never exist in a real system. In production you have two common patterns: your own identity server (built with a library like Duende IdentityServer or OpenIddict) or a delegated provider (Auth0, Azure AD, AWS Cognito, Okta). The validation code stays the same — only the issuer and signing key configuration changes.

**Reading next:**

The canonical reference for all options pattern nuances is the official ASP.NET Core documentation on "Options pattern in ASP.NET Core" — specifically the section on options validation and `IValidateOptions<T>` for cross-field rules that Data Annotations cannot express.

---

**Bridge to L07 — EF Core: Modeling and Change Tracking:**

L05 taught you how requests flow. L06 taught you how to lock doors on those requests and read the rules from layered config. L07 moves inside the request — once you have an authenticated, authorized call that needs to persist something, you need EF Core. The change tracker is the mechanism that watches your objects and writes SQL you never typed. Understanding entity states (Added, Modified, Unchanged, Deleted, Detached) is the prerequisite for everything EF Core does. That is the focus of the next rung.
