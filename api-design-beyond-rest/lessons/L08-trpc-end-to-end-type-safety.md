# Lesson 8: tRPC and End-to-End Type Safety

> **The contract lives in the code itself**: tRPC eliminates the schema artifact entirely — the server's TypeScript types are the contract, inferred directly by the client through a shared build, so a return-type change surfaces as a compile-time error before a single byte crosses the wire.

**Tier:** Advanced  ·  **Lesson handle:** A small tRPC router (one query, one input-validated mutation) and a client call site, plus a prose walkthrough of exactly what breaks and where when the mutation's return type changes, and a written statement of the shared-build constraint and one scenario where tRPC is the wrong tool.

---

## Intuition

Picture two colleagues sharing the same Google Doc. One person is writing the body of a report; the other is maintaining the table of contents in the sidebar. The table of contents is not a separate exported PDF that has to be kept in sync manually — it is a live reflection of the headings in the document itself. The moment the first person renames a section from "Revenue Projections" to "Financial Outlook," the table of contents updates. There is no export step. There is no artifact to regenerate. There is no risk of the TOC pointing to a heading that no longer exists.

That is precisely what tRPC does for a full-stack TypeScript application.

In a traditional REST API, the server publishes a contract — an OpenAPI spec, or just informal documentation — and the client is written against that contract. When the server changes, someone must update the spec, someone must regenerate any client code, and until both sides are updated and deployed in sync, there is a window where the client and server disagree. The contract is a separate artifact, and artifacts go stale.

In a GraphQL API, the contract is the SDL schema — a language-agnostic text file that both the server and code-generation tools consume. It is more formal and tooled than an OpenAPI spec, but it is still a separate artifact. You write it, you validate it, you run codegen, you check in the generated types.

In a gRPC API, the contract is the `.proto` file — even more rigorous, even more language-agnostic, even more explicitly versioned. Excellent for polyglot systems; still a separate artifact.

tRPC throws out the artifact entirely. The server defines procedures using plain TypeScript. The client imports nothing but the TypeScript *type* of the server's router — not the implementation, just the shape. TypeScript's inference engine does the rest. If the server changes a return type, the client's TypeScript immediately knows about it, because it is looking directly at the same type definition. The table of contents is always current because it is the document.

This analogy has a sharp edge: two people can only share the same Google Doc if they are both working in Google Docs. You cannot have one person in Google Docs and another in Microsoft Word and expect the real-time sync to work. tRPC's "same document" requires TypeScript on both ends, in a build where both ends can see each other's types. That constraint is the entire ballgame.

---

## What's Actually Happening

### No schema language, no codegen — the server's TS types ARE the contract

When you define a tRPC procedure, you write a TypeScript function. That function has an input type (usually derived from a runtime validation schema) and a return type (inferred from whatever the function returns). Those types live in ordinary TypeScript source files. There is no intermediate representation. There is no compilation step that produces a `.proto` file or an SDL file. The types are the types.

This means there is nothing to publish, nothing to version as a separate artifact, and nothing to regenerate. The consequence — both the benefit and the constraint — is that the only way to consume those types is to be inside the same TypeScript type system. A Python service cannot import a TypeScript type. A Go client cannot. A browser extension written in plain JavaScript without a TypeScript build step cannot consume them in a meaningful way. The contract is TypeScript-native and TypeScript-only.

Compare this to the sibling paradigms:

- **GraphQL's contract** is the SDL. Language-agnostic text. Any client in any language can introspect it or codegen from it.
- **gRPC's contract** is the `.proto` file. Language-agnostic binary-IDL text. Code generation targets a dozen languages.
- **tRPC's contract** is inferred TypeScript types. Statically typed JavaScript only.

None of these is universally better. They are different tools with different reach. tRPC's reach is narrow and its ergonomics within that reach are extraordinary.

### The client infers types directly through the shared build

When a tRPC client is set up, it is typed with the server's router type via a generic parameter. Conceptually:

```typescript
// On the server — simplified illustration
export type AppRouter = typeof appRouter;

// On the client — simplified illustration
const trpc = createTRPCClient<AppRouter>({ ... });
```

The client receives `AppRouter` as a type-level argument. It uses that type to know what procedures exist, what their inputs look like, and what their return values look like. At runtime, `AppRouter` is entirely erased — TypeScript types do not exist at runtime. The client is just making HTTP requests. But at compile time, every call site is fully typed.

The phrase "shared build" means the client's TypeScript compiler can see the file that exports `AppRouter`. In a monorepo, that might mean both the `apps/web` package and the `apps/server` package depend on a shared `packages/api` package that re-exports the router type. In a simpler setup, the frontend and backend might live in the same project entirely. Either way, there is a direct file-system dependency between the two build targets — the frontend build cannot succeed without access to the server's type definition.

### A server change becomes a client-side compile-time type error

This is the payoff. Suppose the server currently has a `getUser` query that returns:

```typescript
{ id: string; name: string; email: string }
```

The client calls it and accesses `.email`. Everything compiles. Now a backend engineer decides that email should be moved into a nested `contact` object:

```typescript
{ id: string; name: string; contact: { email: string; phone: string } }
```

The moment this change is saved, any client code that accesses `.email` directly on the result fails to compile. The TypeScript Language Server underlines it red. The CI build fails before any deployment. No runtime error, no silent undefined, no late-night production incident where the client shows a blank email field. The type system catches it at the boundary where the contract changed.

This is what "end-to-end type safety" means in practice. It is not just that the server is typed and the client is typed — lots of systems have that. It is that the server's types are *the* client's types, with no translation layer in between, so a change in one produces an immediate, loud, inescapable signal in the other.

### Procedures: queries and mutations defined on a router

tRPC organizes server-side logic into procedures, which are roughly analogous to endpoint handlers. There are two primary kinds:

**Query procedures** are for reading data. They are semantically idempotent — calling them multiple times with the same input should return the same (or equivalent) result. Under the hood, tRPC maps them to HTTP GET requests by default (or POST, depending on configuration), but the HTTP method is an implementation detail hidden from the developer.

**Mutation procedures** are for writing data. They change state. They map to HTTP POST requests by default.

(A third kind, subscription procedures, exists for real-time use cases, but is outside this lesson's scope.)

Procedures are collected onto a **router**. Routers can be nested — you might have an `authRouter`, a `userRouter`, and a `postRouter` that are all merged into one top-level `appRouter`. This nesting produces a namespaced type structure, so the client accesses procedures with paths like `trpc.user.getById.query(...)` or `trpc.post.create.mutate(...)`.

The router is the shape of the API. Exporting its type is how the client gains access to that shape.

### Input validation at the boundary with a runtime schema library

Here is a subtlety that trips up nearly everyone who learns tRPC through a quick demo: **TypeScript types do not exist at runtime**.

When an HTTP request arrives at the server, the body is a JSON blob — raw bytes that TypeScript knows nothing about. If the mutation expects `{ title: string; body: string }`, TypeScript enforces that at compile time in files that call the mutation, but TypeScript cannot stop a curl command from sending `{ title: 42, body: null }`. At runtime, that input arrives and TypeScript is not there to check it.

This is why tRPC requires — and idiomatically integrates with — a **runtime validation library** such as Zod, Valibot, or Yup. When you define a procedure's input, you provide a runtime validator:

```typescript
// Illustrative — exact API varies by tRPC version
.input(z.object({
  title: z.string().min(1).max(200),
  body: z.string(),
}))
```

This validator runs at request time, before your handler logic executes. If the incoming data fails validation, tRPC rejects the request with a structured error before your code ever sees it. The TypeScript types that the client infers for the input are *derived from* this runtime validator — Zod (for example) can produce a TypeScript type from a schema definition, so the types and the runtime validation stay in sync. But the validation is doing real work; the types alone are not.

This is not a weakness of tRPC — it is correct behavior. Runtime validation is always necessary at any trust boundary. The point is that tRPC does not let you forget this: you attach the validator to the procedure definition, and the types flow out of it.

### The hard constraint — TypeScript on both ends sharing a build

This constraint deserves its own careful treatment because it is easy to underestimate.

"TypeScript on both ends" means both the server and the client are TypeScript projects. Node.js, Deno, Bun — all fine for the server. A React app, a Next.js app, a Svelte kit project — all fine for the client, as long as they use TypeScript.

"Sharing a build" means the client's TypeScript compiler can resolve the import of the router type. This is not merely a runtime concern — it is a static analysis concern. If the `AppRouter` type lives in `server/src/router.ts`, the client's `tsconfig.json` must be configured such that `import type { AppRouter } from '../../server/src/router'` (or an equivalent package import) resolves successfully.

In practice this usually means one of:

- A **monorepo** (Turborepo, Nx, pnpm workspaces, etc.) where the server and client are separate packages but can cross-import type-only dependencies.
- A **single project** where frontend and backend code coexist in the same repository and the same TypeScript configuration.

What it cannot mean:

- Separate repositories with no shared package.
- A server written in a language other than TypeScript.
- A client that is a native mobile app in Swift or Kotlin with no TypeScript build.
- A third-party developer building an integration against your API.

If any of those constraints apply, tRPC is the wrong tool. Not a suboptimal tool — the wrong one.

### Why it's ideal for full-stack TS products and useless for polyglot or public APIs

The use case tRPC was designed for is the full-stack TypeScript application built by a team that controls both the server and the client, where those two things live in the same monorepo or the same repository. This is a very common shape for SaaS products, internal tools, and startup MVPs. In that context, tRPC is genuinely remarkable: zero codegen overhead, instant type feedback across the stack, refactoring that propagates correctly, and no schema to maintain.

The use cases where tRPC fails completely:

- **Public APIs** that third-party developers will consume. A developer building a Python script against your API cannot use tRPC types. You need a language-agnostic contract: REST+OpenAPI, GraphQL SDL, or a `.proto` file.
- **Mobile clients** in Swift, Kotlin, or Dart. No TypeScript build, no type inference. You would have to wrap tRPC in a REST or GraphQL layer, at which point you are not using tRPC for the client.
- **Microservices in multiple languages**. If your order service is TypeScript but your inventory service is Go, the Go service cannot import TypeScript types.
- **Teams with strict API-first design requirements**. If your organization requires an API specification document before implementation begins, tRPC provides no such artifact.

The decision is not "tRPC vs GraphQL vs gRPC" in some abstract quality ranking. It is "which contract paradigm fits the boundaries, consumers, and languages involved?"

### Placing it against siblings: no language-agnostic artifact

The deepest conceptual difference between tRPC and its siblings is this: tRPC produces no language-agnostic contract artifact.

A GraphQL SDL file is text. A developer reading it in any language understands it. Tools in Ruby, Python, Java, and C# can parse it and generate clients from it. It can be version-controlled independently of any implementation.

A `.proto` file is similarly language-agnostic. The protobuf compiler targets over a dozen languages. The file describes the contract in terms that any conforming implementation in any language must satisfy.

A tRPC router's type is none of these things. It exists only inside TypeScript's type system. It cannot be extracted, published, or consumed by anything outside that system. When the server and client are TypeScript and share a build, this is fine — the type is always present and always current. When they are not, the type is inaccessible in a fundamental way that no tooling can fix.

### Transport is an implementation detail, not the contract

One last point that surprises developers coming from REST: in tRPC, you do not think about HTTP methods, URL paths, or status codes. Those exist — tRPC is built on HTTP — but they are managed by the framework, not the developer.

When you call `trpc.post.create.mutate({ title: "Hello" })`, you are not choosing a URL or an HTTP method. The tRPC client handles that. You are calling a typed function and receiving a typed result. The transport is hidden.

This is a significant ergonomic win for the target use case. It is also a significant limitation for external consumers who need to know "what URL do I POST to and what does the response body look like?" — they have no obvious way to discover that from the TypeScript types alone.

---

## The Workflow (copy this)

Follow these five steps each time you build a tRPC feature. The numbered verification checkpoints are not optional — they confirm you have not broken the type safety contract.

**Step 1: Define the router with procedures.**

Create the tRPC router in your server package. For each operation, choose a query (read, idempotent) or mutation (write, state-changing) and write the handler. At this stage, skip input validation temporarily just to get the shape right; you will add it in Step 2.

Verify: The router file compiles with no errors. The exported type reflects the procedures you defined.

**Step 2: Attach runtime input validation to every procedure that accepts input.**

For each procedure with an `.input(...)` call, supply a runtime validator (Zod is the most common choice). The validator should reject malformed input before your handler logic runs. Ensure the validator covers every field the handler uses, including optional fields and their types.

Verify: Pass obviously malformed input in a test or a direct HTTP call (e.g., a missing required field). Confirm the procedure returns a validation error rather than throwing an unhandled exception or silently proceeding with undefined values.

**Step 3: Export only the router's type, not its implementation, to the client.**

In the file that the client imports from — whether that is a shared package's `index.ts` or a direct cross-package import — export the type of the router using `export type`, not a value export. The client should be able to import the type without pulling in any server-only dependencies (database connections, environment secrets, Node.js-only modules).

Verify: Check that the client build does not accidentally bundle server-only code. A misconfigured export is a common and dangerous mistake — it can expose database credentials in a browser bundle.

**Step 4: Call procedures from the client with full inference.**

Set up the tRPC client in your frontend, passing the `AppRouter` type as a generic argument. Write call sites using the namespaced procedure paths. Do not annotate types manually at the call site — let inference do the work. The return value and error types should be fully inferred.

Verify: Hover over a return value in your editor. The inferred type should match what the server procedure returns. If you see `any` or `unknown`, the type export is misconfigured.

**Step 5: Change a return type and watch the type error propagate.**

As a deliberate exercise (and as part of any non-trivial refactor), change a return type on a server procedure. Save the file. Without running any codegen or rebuilding anything, observe the client call sites that consumed the old type. They should immediately show type errors in your editor and fail to compile.

Verify: The CI build fails at the client call site, not at the server. This confirms end-to-end type safety is working correctly.

---

## Produce the Artifact

Below is a complete, self-contained illustration of a tRPC router and client call site. This is written as a structural template — the exact tRPC API surface (method names, configuration options) may evolve across versions; verify against current tRPC documentation before using in production.

```typescript
// === SERVER SIDE ===
// packages/api/src/router.ts

import { z } from "zod";
import { initTRPC } from "@trpc/server";

// Initialize tRPC — done once per application
const t = initTRPC.create();

// A simple in-memory store to illustrate state changes
const posts: Array<{ id: string; title: string; publishedAt: string }> = [];

export const appRouter = t.router({

  // --- Query procedure: read a post by id ---
  getPost: t.procedure
    .input(
      z.object({
        id: z.string().uuid("id must be a valid UUID"),
      })
    )
    .query(({ input }) => {
      const post = posts.find((p) => p.id === input.id);
      if (!post) {
        // tRPC has a TRPCError class for structured errors
        throw new Error(`Post not found: ${input.id}`);
      }
      // Return type is inferred from this return value:
      // { id: string; title: string; publishedAt: string }
      return post;
    }),

  // --- Mutation procedure: create a post ---
  createPost: t.procedure
    .input(
      z.object({
        title: z.string().min(1, "title cannot be empty").max(200),
      })
    )
    .mutation(({ input }) => {
      const newPost = {
        id: crypto.randomUUID(),
        title: input.title,
        publishedAt: new Date().toISOString(),
      };
      posts.push(newPost);
      // Return type is inferred:
      // { id: string; title: string; publishedAt: string }
      return newPost;
    }),

});

// Export ONLY the type — never the implementation
// The client imports this type; it never runs this file
export type AppRouter = typeof appRouter;
```

```typescript
// === CLIENT SIDE ===
// apps/web/src/lib/trpc.ts

import { createTRPCClient, httpBatchLink } from "@trpc/client";
// Type-only import — zero runtime cost, zero server code bundled
import type { AppRouter } from "@api/router";

export const trpc = createTRPCClient<AppRouter>({
  links: [
    httpBatchLink({
      url: "/api/trpc",
    }),
  ],
});
```

```typescript
// apps/web/src/components/CreatePost.tsx  (illustrative)

import { trpc } from "../lib/trpc";

async function handleSubmit(title: string) {
  // TypeScript infers the return type from the server procedure.
  // result: { id: string; title: string; publishedAt: string }
  const result = await trpc.createPost.mutate({ title });

  console.log(result.id);          // string — fine
  console.log(result.publishedAt); // string — fine
  console.log(result.title);       // string — fine
}
```

**Prose walkthrough of the break path:**

Now suppose a backend engineer decides that `publishedAt` should be renamed to `createdAt` to align with a new naming convention across the codebase. They change the server's `createPost` mutation:

```typescript
// Changed on the server
const newPost = {
  id: crypto.randomUUID(),
  title: input.title,
  createdAt: new Date().toISOString(), // was: publishedAt
};
```

No codegen is run. No schema file is updated. The moment the server file is saved:

1. TypeScript recomputes the return type of `createPost`. It is now `{ id: string; title: string; createdAt: string }`. The field `publishedAt` no longer exists in the inferred type.

2. The `AppRouter` type, which is `typeof appRouter`, reflects this immediately. It now says `createPost` returns an object with `createdAt`, not `publishedAt`.

3. In `CreatePost.tsx`, the line `console.log(result.publishedAt)` now produces a TypeScript error: *"Property 'publishedAt' does not exist on type '{ id: string; title: string; createdAt: string }'"*. The error appears inline in the editor and causes the build to fail.

4. The developer sees the error, updates the client call site to use `result.createdAt`, and the build passes.

No deployment happened. No runtime error surfaced. No test had to be written specifically to catch this (though tests are still valuable for logic verification). The type system caught the contract violation at the earliest possible moment.

**The shared-build constraint and where tRPC is wrong:**

tRPC requires TypeScript on both the server and client, with the client's TypeScript build able to resolve the server's router type. This is typically achieved through a monorepo or a single shared project.

tRPC is the wrong choice when the API will be consumed by developers outside your organization who do not use TypeScript, when the client is a native mobile app in Swift or Kotlin, when the server is written in a language other than TypeScript, or when your organization requires a language-agnostic API specification document as a deliverable. In those cases, GraphQL (with its SDL) or gRPC (with its `.proto` file) provides a contract artifact that can be shared, versioned, and consumed by any conforming tool or language.

---

## Pitfalls

**Pitfall 1: Thinking inferred types validate runtime input**

The tell: A developer removes the `.input(z.object(...))` call from a procedure because "the TypeScript types already enforce the shape." The procedure compiles cleanly. The handler receives malformed data from a direct HTTP call, crashes with a null-reference error, and the stack trace points inside the business logic rather than at the boundary.

Fix: Always attach a runtime validator to every procedure that accepts external input. The TypeScript types tell the compiler what shape to expect; the runtime validator enforces that shape against actual bytes. They are complementary, not redundant. Think of the TypeScript type as a blueprint and the Zod schema as the inspector who checks the building against the blueprint before anyone moves in.

**Pitfall 2: Using tRPC for a public or polyglot API**

The tell: A team builds their core product API on tRPC and later wants to publish a developer API for third-party integrations. They discover that external developers cannot consume the TypeScript types, there is no OpenAPI spec to point them to, and the URL structure is opaque. The team is forced to build a separate REST or GraphQL layer on top, duplicating logic.

Fix: Choose the contract paradigm before writing a line of code, based on who the consumers are and what languages they use. If there is any chance the API will be consumed outside a TypeScript monorepo, use a paradigm that produces a language-agnostic artifact.

**Pitfall 3: Importing server implementation instead of just its type**

The tell: The client imports `appRouter` (the value) rather than `AppRouter` (the type). The build succeeds, but the browser bundle now contains the router's implementation — which may include database drivers, environment variable reads, or other Node.js-only code. The app crashes in the browser, or worse, secrets leak into the client bundle silently.

Fix: Use `export type AppRouter = typeof appRouter` on the server and `import type { AppRouter } from '...'` on the client. The `type` keyword is not optional; it is the mechanism that prevents value imports from crossing the boundary. Configure your bundler to warn on accidental non-type cross-boundary imports.

**Pitfall 4: Breaking the shared build boundary**

The tell: A developer extracts the backend into a separate repository for organizational reasons, without setting up a shared package to re-export the router type. The frontend still has a stale copy of the router type checked in as a plain TypeScript file, which is updated manually when someone remembers. The end-to-end type safety guarantee disappears silently — the build still passes, but it is passing against an outdated type snapshot.

Fix: The shared-build requirement is structural, not incidental. The client must be able to import the type from a source that is always current — either a live cross-package import in a monorepo, or a continuously published package that is updated on every server change. A manually maintained copy is a schema artifact with extra steps: you have rebuilt the problem tRPC was designed to eliminate.

**Pitfall 5: Assuming there's a versionable contract artifact**

The tell: A team using tRPC tries to implement an API versioning strategy modeled on their previous REST experience. They go looking for a schema file to version or a changelog to generate. There is nothing to version. They attempt to maintain two versions of the router simultaneously and find the type-inference approach makes it awkward — the types are live and always reflect the current state of the code.

Fix: Recognize that tRPC's model for API evolution is different. Because the client and server share a build, they are deployed together. There is no independent versioning of client and server because they are always in sync. If you need independent versioning — because different clients deploy on different schedules — tRPC is not the right tool for that boundary.

**Pitfall 6: Skipping runtime validation because "TypeScript guarantees it"**

The tell: A developer argues that since tRPC infers the input type from the procedure signature, TypeScript already guarantees the input shape, so the Zod schema is redundant boilerplate. They remove it. A security researcher submits a crafted request directly to the HTTP endpoint, bypassing the TypeScript application entirely, and the handler processes malformed data.

Fix: TypeScript type safety applies to code that goes through the TypeScript compiler. Any HTTP request from any client — a browser, curl, a competing service, an attacker — bypasses the TypeScript compiler entirely and hits the server as raw bytes. Runtime validation is not about trusting other TypeScript code; it is about not trusting the network. These are different threat models. Always validate at trust boundaries.

---

## Terms Used

- **tRPC**: A TypeScript library for building end-to-end type-safe APIs without a separate schema language. The server's TypeScript router type serves as the contract, inferred directly by the client.

- **Type inference**: TypeScript's ability to automatically determine the type of an expression from the values and functions involved, without requiring an explicit type annotation.

- **Router (tRPC)**: The top-level tRPC object that collects procedures into a namespaced structure. The router's type is exported and used by the client to understand the API surface.

- **Procedure**: A single callable unit in a tRPC router, analogous to an endpoint. Procedures have a kind (query or mutation), optional input validation, and a handler function.

- **Query procedure**: A tRPC procedure for reading data. Semantically idempotent. Mapped to HTTP GET by default.

- **Mutation procedure**: A tRPC procedure for writing or changing state. Mapped to HTTP POST by default.

- **Compile-time error**: An error detected by the TypeScript compiler before the program runs. In tRPC, a change to a server procedure's return type that is not reflected in client call sites produces compile-time errors that prevent the build from succeeding.

- **Runtime validation**: Checking the shape and values of data at the moment the program is running, using code that executes on the CPU — not the TypeScript compiler. Necessary at trust boundaries because TypeScript types are erased before execution.

- **Schema-validation library**: A library such as Zod, Valibot, or Yup that defines data shapes in TypeScript and validates real values against those shapes at runtime, optionally producing TypeScript types as a byproduct.

- **Shared build**: The structural requirement in tRPC that the client's TypeScript compiler can resolve and type-check against the server's router type definition. Typically achieved via a monorepo or shared package.

- **Monorepo**: A single version-control repository that contains multiple related packages or applications, allowing them to share code and type definitions across package boundaries.

- **End-to-end type safety**: The property that a change to a data shape on one end of a system (server or client) produces type errors at every other location that uses that shape, without any manual synchronization step.

- **Contract artifact**: A language-agnostic file or document that describes an API contract — such as an OpenAPI spec, GraphQL SDL, or `.proto` file. tRPC produces no contract artifact; the contract is the TypeScript type itself, which is not language-agnostic.

---

## Going Deeper

**Read:**
Consult the current tRPC documentation (trpc.io) for the up-to-date API surface, because tRPC has evolved significantly across major versions and specific method names, configuration patterns, and integration details change. Pay particular attention to the section on context and middleware, which is how authentication and per-request state are threaded through procedures in production applications. Also read the section on error handling to understand the structured error format tRPC uses and how the client surfaces it.

**Practice:**
Take a small existing tRPC router and perform a deliberate breaking refactor: rename a field in a mutation's return type. Observe where the errors surface, in what order, and how the TypeScript Language Server reports them. Then perform a non-breaking additive change: add a new optional field to the same return type. Confirm that the client call sites continue to compile without modification — this is the additive-change property and it works the same in tRPC as in any other paradigm. Finally, try to use the router from a call site that is not in the shared build (simulate this by copying the type to a separate file and modifying the server's version). Observe that the types diverge silently, and reflect on what this means for the shared-build constraint.

**Bridge to Rung 9 — the problems every paradigm shares:**
tRPC, GraphQL, and gRPC each solve the contract-definition problem differently. But once you have a contract, every paradigm faces the same set of harder problems: how do you handle breaking changes safely when clients and servers cannot always deploy in lockstep? How do you paginate large result sets in a way clients can navigate? How do you ensure that a write operation is not accidentally applied twice when a network failure causes the client to retry? These are not paradigm-specific problems — they are fundamental challenges of distributed systems that sit above the choice of contract language. Rung 9 addresses them directly, and the answers apply whether your contract is a TypeScript type, an SDL file, or a `.proto` definition.
