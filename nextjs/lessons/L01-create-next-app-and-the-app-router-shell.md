---
title: "L01 — Your First App Router Page"
tier: Beginner
rung: 1
series: "Next.js — Production React Framework"
tags: [nextjs, app-router, routing, layout, beginner]
---

# Your First App Router Page
> **Folders are routes, files are pages**: the file system is the router — no config needed.

**Tier:** Beginner  ·  **Lesson handle:** Scaffold a fresh app with `create-next-app`, add a `/about` route by creating `app/about/page.tsx`, share a nav via the root layout, and link between pages with `next/link`.

---

## Intuition

Think of your project's `app/` directory as a street map of your website. Every folder is a street, and a file called `page.tsx` inside that folder is the building that sits on it. If you want a building at the corner of `/about`, you put a `page.tsx` file inside a folder called `about`. If you want a building at `/blog/hello-world`, you nest: `blog/hello-world/page.tsx`. The URL is literally the folder path, spelled out.

This might sound almost too simple, but it has a profound consequence: **you never maintain a separate routing configuration file**. There is no `routes.js`, no `<Routes>` component, no array of path/component pairs. The file tree *is* the configuration. When you rename a folder, the URL changes. When you delete a folder, the route disappears. The router and the file system are the same thing.

The second half of the mental model is **layouts**. A layout is a wrapper that surrounds one or more pages. Imagine every folder can optionally have a `layout.tsx` next to its `page.tsx`. That layout wraps everything inside that folder, and it stays mounted across navigations — meaning if you put a navigation bar in a layout, it does not unmount and remount every time the user clicks a link. It just sits there while the page content underneath it swaps out. The root layout, at `app/layout.tsx`, wraps your entire application. It is the one required file in the whole system because it is responsible for emitting the `<html>` and `<body>` tags.

If you have used React Router or Vue Router before, here is the shift in thinking: instead of describing your route tree in JavaScript, you *are* your route tree in the file system. The framework reads the folder structure and generates all the wiring for you.

---

## What's actually happening

When the Next.js dev server starts, it scans the `app/` directory and builds a **route tree** from the folder and file structure it finds. The rules are precise:

**Special filenames** — Next.js only treats a small set of filenames as meaningful. Everything else is ignored by the router, so you can freely colocate components, tests, or utilities inside `app/` without worrying that they become routes.

The four you need right now:

| File | What it does |
|------|-------------|
| `page.tsx` | Makes the folder's path publicly accessible as a URL. Exports a React component rendered as the page. |
| `layout.tsx` | Wraps `page.tsx` (and all nested routes) in a persistent shell. Receives a `children` prop. |
| `loading.tsx` | (Future lesson) Shows a fallback while the page's async data loads. |
| `error.tsx` | (Future lesson) Catches rendering errors and shows a fallback UI. |

**How the route is resolved** — When a request arrives for `/about`, Next.js walks the `app/` directory looking for `app/about/page.tsx`. If it exists, it renders that file's default export, wrapping it first in every `layout.tsx` it encountered on the way down: `app/layout.tsx` (root) → `app/about/layout.tsx` (if it exists) → `app/about/page.tsx`. This nesting is automatic and composes cleanly.

**The root layout is mandatory** — `app/layout.tsx` must exist and must render `<html>` and `<body>` tags. This is because Next.js does not have a separate HTML shell file (unlike CRA's `public/index.html`). The root layout *is* that shell. If you delete it, the app fails to compile.

**`next/link` vs `<a>`** — When you navigate between pages in a Next.js app, you should use the `<Link>` component from `next/link` rather than a plain `<a>` tag. The difference: `<a>` triggers a full browser navigation (HTTP round-trip, full page reload, React re-mounts from scratch). `<Link>` performs a **client-side navigation** — it swaps only the changed page segment without reloading the shell, preserving scroll state and keeping the layout mounted. It also **prefetches** linked routes automatically in production: when a `<Link>` scrolls into the viewport, Next.js quietly fetches that route in the background so the click feels instant.

**TypeScript by default** — `create-next-app` scaffolds TypeScript out of the box (`.tsx` files). You do not need to configure anything; the type checking just works. If you genuinely want plain JavaScript, pass `--no-typescript` at scaffold time, but there is no good reason to do so for a new project.

**Turbopack in development** — As of recent versions, `create-next-app` enables Turbopack as the default dev bundler. Turbopack is Vercel's Rust-based replacement for Webpack and provides noticeably faster cold-start and HMR times. You don't need to configure it; it's on. In production builds, Next.js still uses its own compiler pipeline.

---

## The workflow (copy this)

Follow these steps in order. Each one has a verification you can perform before moving on.

**1. Scaffold the project**

```bash
npx create-next-app@latest my-app
```

The CLI will prompt you interactively. Recommended answers for learning:

```
Would you like to use TypeScript?          › Yes
Would you like to use ESLint?              › Yes
Would you like to use Tailwind CSS?        › Yes (optional but common)
Would you like your code inside a src/ directory?  › No  (keep it simple for now)
Would you like to use App Router?          › Yes  ← critical
Would you like to use Turbopack for next dev?      › Yes
Would you like to customize the import alias?      › No
```

Verify: `ls my-app` should show an `app/` directory (not `pages/`). If you see `pages/`, you accidentally chose the Pages Router. Delete the folder and re-scaffold.

**2. Run the dev server**

```bash
cd my-app
npm run dev
```

Visit `http://localhost:3000`. You should see the default Next.js welcome page. Verify: the terminal should say something like `▲ Next.js 15.x.x` and `Local: http://localhost:3000`.

**3. Inspect the scaffolded structure**

Open the project in your editor. The `app/` directory will contain at minimum:

```
app/
  layout.tsx      ← root layout (required)
  page.tsx        ← the / route
  globals.css
```

Open `app/layout.tsx`. Notice it:
- Accepts a `children` prop typed as `React.ReactNode`
- Renders `<html>` and `<body>` tags
- Passes `{children}` inside the body

Open `app/page.tsx`. Notice it is just a React component that returns JSX. There is no `getStaticProps`, no `getServerSideProps`, nothing special — just a component.

**4. Create the `/about` route**

Create a new folder: `app/about/`
Inside it, create `app/about/page.tsx`:

```tsx
export default function AboutPage() {
  return (
    <main>
      <h1>About</h1>
      <p>This is the about page.</p>
    </main>
  );
}
```

Verify: visit `http://localhost:3000/about`. You should see your "About" heading without restarting the server.

**5. Add a nav to the root layout**

Edit `app/layout.tsx` to include a navigation bar. You will use `<Link>` from `next/link`:

```tsx
import Link from "next/link";
import "./globals.css";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        <nav>
          <Link href="/">Home</Link>
          {" · "}
          <Link href="/about">About</Link>
        </nav>
        <main>{children}</main>
      </body>
    </html>
  );
}
```

Verify: both routes (`/` and `/about`) should now show the nav. Click the links and watch the URL change without a full page reload — the nav stays in place.

**6. Add page-level metadata (optional but good habit)**

Next.js provides a `metadata` export for setting the `<title>` and `<meta>` tags for a page. Add it to your about page:

```tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "About | My App",
  description: "Learn more about this project.",
};

export default function AboutPage() {
  return (
    <main>
      <h1>About</h1>
      <p>This is the about page.</p>
    </main>
  );
}
```

Verify: check the browser tab title when you visit `/about`. It should say "About | My App".

---

## Produce the artifact

At the end of this lesson your project structure should look exactly like this:

```
my-app/
├── app/
│   ├── about/
│   │   └── page.tsx          ← your new /about route
│   ├── globals.css
│   ├── layout.tsx            ← root layout with <nav>
│   └── page.tsx              ← / route (home)
├── public/
├── next.config.ts
├── package.json
└── tsconfig.json
```

**`app/layout.tsx`** — the root layout that wraps every page:

```tsx
import Link from "next/link";
import "./globals.css";

export const metadata = {
  title: "My App",
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        <nav style={{ padding: "1rem", borderBottom: "1px solid #eee" }}>
          <Link href="/">Home</Link>
          {" · "}
          <Link href="/about">About</Link>
        </nav>
        {children}
      </body>
    </html>
  );
}
```

**`app/page.tsx`** — the home page at `/`:

```tsx
export default function HomePage() {
  return (
    <main style={{ padding: "2rem" }}>
      <h1>Home</h1>
      <p>Welcome to my Next.js app.</p>
    </main>
  );
}
```

**`app/about/page.tsx`** — the about page at `/about`:

```tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "About | My App",
};

export default function AboutPage() {
  return (
    <main style={{ padding: "2rem" }}>
      <h1>About</h1>
      <p>This is the about page.</p>
    </main>
  );
}
```

**Proof you built it correctly (not copied blindly):**
1. Visit `/` — see Home page with nav.
2. Visit `/about` — see About page with the same nav, different content.
3. Click between them — the nav stays mounted, only the content changes.
4. Now rename the folder `app/about/` to `app/about-us/`. Without changing any code, `/about` returns a 404 and `/about-us` shows your page. This confirms you understand the mechanism: the folder name *is* the URL segment.
5. Rename it back.

---

## Pitfalls

**Pitfall 1: Using `pages/` instead of `app/`**

If your scaffold created a `pages/` directory instead of `app/`, you are on the Pages Router, not the App Router. The two systems are structurally different. This guide is for the App Router exclusively. Re-scaffold with the correct answer, or manually check that `next.config.ts` does not have any configuration that disables App Router.

Fix: when running `create-next-app`, answer "Yes" to "Would you like to use App Router?"

---

**Pitfall 2: Naming the file anything other than `page.tsx`**

The file must be named exactly `page.tsx` (or `page.js` for JavaScript). A file named `about.tsx` or `index.tsx` inside `app/about/` will be ignored by the router. The route will 404.

Fix: rename the file to `page.tsx`. Remember: only the *filename* is special; the folder name becomes the URL segment.

---

**Pitfall 3: Forgetting the default export**

Every `page.tsx` must have a default export. If you only have named exports, Next.js cannot find the component to render.

```tsx
// Wrong — named export only
export function AboutPage() { ... }

// Right — default export
export default function AboutPage() { ... }
```

Fix: add `export default` to your component function.

---

**Pitfall 4: Using `<a>` instead of `<Link>` for internal navigation**

A plain `<a href="/about">` works, but it triggers a full page reload — the browser makes a fresh HTTP request, React tears down and re-mounts from scratch, and any in-memory state is lost. You also lose prefetching.

```tsx
// Wrong — full page reload
<a href="/about">About</a>

// Right — client-side navigation with prefetching
import Link from "next/link";
<Link href="/about">About</Link>
```

Fix: import `Link` from `"next/link"` for all internal links. Use `<a>` only for external links (opening another domain).

---

**Pitfall 5: Trying to add `<html>` and `<body>` in a page file**

Only the root layout should contain `<html>` and `<body>`. If you add them to a page, Next.js will warn you and the HTML will be malformed.

Fix: keep `<html>` and `<body>` exclusively in `app/layout.tsx`. Pages return the content that goes *inside* the body, not the document shell.

---

**Pitfall 6: Confusing the `app/` directory with the `public/` directory**

`public/` is for static assets (images, fonts, favicons) served directly by the web server. Files in `public/` are not routes. `app/` is for your React pages and layouts. A file at `public/about/index.html` does not create a `/about` route in the App Router sense.

Fix: keep your React components in `app/`. Keep static files in `public/`.

---

**Pitfall 7: Expecting hot reload for `layout.tsx` changes to always be instant**

Layout changes sometimes require a manual browser refresh during development, especially if you change the outer `<html>` or `<body>` structure. This is a known edge case in the dev server's hot-reload system. It is not a bug in your code.

Fix: if a layout change doesn't appear, press `Cmd+R` / `Ctrl+R` to hard-refresh.

---

**Pitfall 8: Creating a route group folder and being surprised the segment doesn't appear in the URL**

Next.js has a feature called **route groups**: wrapping a folder name in parentheses — like `(marketing)` — creates a folder that is *invisible* to the router. It's used for organizational purposes without affecting URLs. If you accidentally name a folder `(about)` instead of `about`, visiting `/about` will 404.

Fix: for real URL segments, use plain folder names without parentheses. Use `(name)` only when you explicitly want a folder that doesn't become part of the URL.

---

## Terms used

**App Router**
The routing system introduced in Next.js 13 and made stable in Next.js 14, based on the `app/` directory. Distinct from the older Pages Router (`pages/` directory). All lessons in this series use the App Router.

**`page.tsx`**
The special filename that makes a folder's path accessible as a public URL. Exports a React component that Next.js renders as the page content. Without this file, the folder exists on disk but the URL returns a 404.

**`layout.tsx`**
A wrapper component that persists across navigations within its folder scope. Receives `children` (the page or nested layout) as a prop. The root layout at `app/layout.tsx` is required and must render `<html>` and `<body>`.

**Root layout**
The `layout.tsx` file at the top of the `app/` directory. Wraps every page in the entire application. The only place that should contain `<html>` and `<body>` tags.

**Route segment**
One part of a URL path, separated by slashes. In `/blog/hello-world`, there are two segments: `blog` and `hello-world`. Each segment corresponds to a folder in the `app/` directory.

**File-system router**
A routing model where the URL structure is determined by the directory and file structure, rather than by explicit route declarations in code. Next.js's App Router is a file-system router.

**`next/link`**
The `<Link>` component from Next.js that enables client-side navigation between pages. Prefetches linked routes in production when they enter the viewport. Use it for all internal links in place of `<a>`.

**Client-side navigation**
Navigation that happens in the browser without a full HTTP round-trip. The JavaScript already loaded in the browser updates the URL and swaps the page content, keeping the shell (layout) mounted and preserving in-memory state.

**Prefetching**
Proactively loading a route's code and data before the user clicks the link, so the navigation feels instant. `<Link>` does this automatically in production when it scrolls into view.

**`metadata` export**
A named export from a `page.tsx` or `layout.tsx` that tells Next.js what to put in the page's `<title>` and `<meta>` tags. Next.js generates the HTML head automatically from this object — you never write `<head>` tags manually in the App Router.

**Turbopack**
Vercel's Rust-based JavaScript bundler used by Next.js in development mode. Replaces Webpack for faster startup and hot-module replacement. Enabled by default in recent `create-next-app` scaffolds.

**Route group**
A folder whose name is wrapped in parentheses, e.g., `(marketing)`. The folder provides organizational structure without adding a URL segment. Not needed at this stage, but important to know so you aren't confused if you see it in a real codebase.

---

## Going deeper

You now have the foundational mental model: folders are routes, `page.tsx` makes them public, `layout.tsx` wraps them, and `<Link>` connects them. Every more advanced Next.js concept builds on top of this structure.

The most important question you have *not* answered yet: in a `page.tsx` file, where does the data come from, and who runs that code — the server or the browser?

**The next rung answers exactly that.** Rung 2 — *Server Components by Default* — reveals that every component in the App Router runs on the server unless you explicitly opt out, and that this single fact changes how you think about data fetching, bundle size, and interactivity. Once you understand the server/client split, every other concept in Next.js (streaming, caching, Server Actions) will make sense immediately.

**Study before the next lesson:** Look at the `app/page.tsx` file created by `create-next-app`. It has no `"use client"` directive at the top. Ask yourself: where is this component rendered — on the server, in the browser, or both? Hold that question. Rung 2 answers it precisely.
