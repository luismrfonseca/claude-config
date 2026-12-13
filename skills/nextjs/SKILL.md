---
name: nextjs
description: How to work in a Next.js App Router project without relying on stale memory, plus a self-hosting checklist for running Next.js in Docker or on your own server instead of Vercel. Use whenever the task touches a Next.js codebase - writing or reviewing pages, layouts, route handlers, Server Functions, caching and revalidation, the proxy/middleware file, `next.config`, or upgrading the framework - and whenever the question is about deploying it yourself - Dockerfile, `output standalone`, several containers behind a load balancer, stale pages after a deploy, "Failed to find Server Action", env vars baked at build time, nginx buffering, ISR with more than one instance. This skill does not teach Next.js APIs; it tells you where the version-matched docs are and what breaks when you self-host. Pages Router projects are out of scope.
---

# Next.js: read the installed docs, then self-host deliberately

Checked against `next@16.5.1` (released December 2026) on 2026-12-13.

Why this skill is thin: the framework changes faster than any summary of it, and the package ships its own documentation. A paraphrase here would be stale within a minor release. What does not ship in an obvious place is the list of things that break when the app leaves Vercel; that is the second half.

## Step 1: find the version and the docs

1. Read `next` in the project's `package.json` (and the lockfile if the range is loose). In a monorepo the package may only be visible from the app's own directory.
2. Pick the documentation source by version:

| Installed version | Where the matching docs are |
|---|---|
| 16.2 and later | `node_modules/next/dist/docs/` (bundled with the package) |
| 16.1 and earlier | Not bundled. `.next-docs/` if the project ran the `agents-md` codemod; otherwise the versioned pages on nextjs.org |

3. If the project root has an `AGENTS.md` with a block between `<!-- BEGIN:nextjs-agent-rules -->` markers, follow it. From 16.5 `next dev` writes and updates that block itself; do not edit inside the markers.
4. Find the page before writing code:
   ```bash
   grep -i '<topic>' node_modules/next/dist/docs/llms.txt
   ```
   `llms.txt` is an index of titles, descriptions and paths relative to `dist/docs/`. If the term is not in the index, grep the Markdown files. App Router pages are under `app/`; ignore `pages/` unless the project uses the Pages Router.
5. Read the page, including deprecation notices, then write the code. Not the other way round.

Older packages use numbered doc paths (`01-app/02-guides/`). Do not hardcode paths from this file; search the index.

## Step 2: things you probably remember wrongly

These are true for 16.x. Each line is a prompt to go and read the page, not a substitute for it.

| You may remember | In 16.x | Read |
|---|---|---|
| `middleware.ts` exporting `middleware` | Renamed to `proxy.ts` exporting `proxy`; runs on the Node.js runtime only. `middleware` is deprecated, and is the one to keep if the edge runtime is required | `app/guides/upgrading/version-16.md`, `app/api-reference/file-conventions/proxy.md` |
| `params`, `searchParams`, `cookies()`, `headers()` read synchronously | Async only; synchronous access was removed | `version-16.md` |
| `--turbopack` flag | Turbopack is the default for `next dev` and `next build` | `version-16.md` |
| `next lint`, and `next build` linting | Command removed; build no longer lints. Run ESLint or Biome directly | `version-16.md` |
| `serverRuntimeConfig` / `publicRuntimeConfig` | Removed; use environment variables | `version-16.md` |
| Parallel route slots without `default.js` | Build fails without an explicit `default.js` | `version-16.md` |
| One caching model (`fetch` cache, `revalidate` exports) | Two: with `cacheComponents: true` the model is `'use cache'`; without it, a separate guide applies. Check `next.config` first | `app/getting-started/caching.md`, `app/guides/caching-without-cache-components.md` |
| `revalidateTag('posts')` | Needs a second argument, a `cacheLife` profile: `revalidateTag('posts', 'max')`. The one-argument form is deprecated and a TypeScript error. For immediate expiry inside a Server Action, `updateTag` | `version-16.md`, `app/api-reference/functions/updateTag.md` |
| Node.js 18 | Minimum is 20.9; TypeScript 5.1 | `version-16.md` |

Before answering a caching question, find out which of the two caching models the project uses. Advice for one is wrong for the other.

## Step 3: upgrading

- From 16.1 the package has its own command: `npx next upgrade` (pnpm, yarn and bun equivalents exist). Older versions use `npx @next/codemod@canary upgrade latest`.
- The command and its codemods cover the mechanical parts. The breaking changes in `app/guides/upgrading/version-<major>.md` still have to be walked through by hand, then verified with the project's build and tests.
- Read the upgrade guide from the **target** version's docs; the bundled copy only updates once the package is upgraded.

## Self-hosting

Use `references/self-hosting.md` when the app runs anywhere other than Vercel. The short version of what to check:

1. **One instance or several?** Most of the list below only bites with more than one.
2. `output: 'standalone'` for Docker images, with `public/` and `.next/static/` copied in by hand.
3. `NEXT_PUBLIC_*` values are inlined at build time. One image promoted across environments cannot vary them.
4. Several instances need: a shared cache handler, the same Server Functions encryption key, and a `deploymentId`.
5. A reverse proxy in front, with buffering off for streamed responses.
6. A drain period on shutdown.

## Writing the answer

- State the Next.js version the answer applies to and which caching model the project uses.
- Cite behaviour, not doc paths, in what the user reads; the paths above are for your own lookup.
- If you could not read the project's `package.json` or `next.config`, say that the version and config are assumed.
- UI work in the Velvet Med frontends follows the `michael` skill and the project's `CLAUDE.md`. Vercel publishes its own official Next.js skills in the `vercel/next.js` repository; if they are installed, prefer them for framework specifics and keep this one for the self-hosting checklist.
