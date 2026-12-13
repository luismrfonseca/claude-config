# Self-hosting Next.js (App Router)

Source: the docs bundled in `next@16.5.1`, read on 2026-12-13: `app/guides/self-hosting.md`, `app/api-reference/config/next-config-js/output.md`, `app/api-reference/config/next-config-js/deploymentId.md`, `app/getting-started/deploying.md`. Re-read the same files in the project's own `node_modules/next/dist/docs/` before acting; they match the installed version and this file may not.

## Deployment options

| Option | Feature support |
|---|---|
| Node.js server (`next start`) | All |
| Docker container | All |
| Static export (`output: 'export'`) | Limited: nothing that needs a server |
| Platform adapters | Varies |

Nothing in the App Router requires Vercel. What changes when self-hosting is who provides the shared cache, the CDN, the image optimizer and the rolling-deploy coordination.

## Docker image

- Set `output: 'standalone'` in `next.config`. The build writes `.next/standalone/` with a minimal `server.js` and only the traced files from `node_modules`. Run it with `node server.js`, not `next start`.
- **`public/` and `.next/static/` are not copied.** Copy them into `standalone/public` and `standalone/.next/static`, or serve them from a CDN. Forgetting this gives a page with no CSS and 404s on assets.
- Listen address: set `HOSTNAME=0.0.0.0` and `PORT` in the container.
- **`.env` and `.env.production` are copied into the standalone output** when the build loads them, and act as runtime defaults. `.env.local` and `.env.production.local` are not copied. Keep secrets out of the copied files; leave `.env` out of the build context with `.dockerignore`, or delete the copies after the build.
- Monorepo: tracing starts at the project directory. Files outside it are missing from the image unless `outputFileTracingRoot` points higher.
- Image Optimization works with `next start` without configuration. On glibc-based Linux it may need allocator configuration to avoid excessive memory use; see the image docs.
- The official reference is the `with-docker` example in the `vercel/next.js` repository. Start from it instead of writing a Dockerfile from memory.

## Environment variables

| Variable kind | When it is read |
|---|---|
| `NEXT_PUBLIC_*` | Inlined into the JavaScript bundle at `next build` |
| Server-only, in dynamically rendered code | At request time |
| Server-only, in prerendered pages | At build time |

Consequences:

- One image promoted through staging and production cannot change a `NEXT_PUBLIC_*` value. Either build per environment or deliver the value at runtime from the server.
- To read a server value at runtime, the code must render dynamically (`await connection()`, or any request-time API such as `cookies()` or `headers()`).
- Code that must run once at server start goes in the `register` function of `instrumentation`.

## One instance versus several

A single `next start` with a persistent disk works without extra configuration. Everything below is needed once there are several instances or ephemeral containers.

| Problem | Cause | Fix |
|---|---|---|
| Different pods serve different versions of a cached page | The cache is in memory (50 MB default) and on each instance's local disk | Custom `cacheHandler` on shared storage and `cacheMaxMemorySize: 0`; for `'use cache'`, `cacheHandlers` |
| `revalidateTag()` only takes effect on one instance | Tag state is local | In `cacheHandlers`: `updateTags()` writes the invalidation to the shared store, `refreshTags()` reads it back before each request, `getExpiration()` answers for a set of tags |
| "Failed to find Server Action" after a deploy or across pods | Each build generates its own encryption key for Server Function closures | Set `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` (base64, 16/24/32 bytes) at **build** time, same for all instances |
| Broken client navigation during a rolling deploy | Version skew between client and server | Set `deploymentId` (or `NEXT_DEPLOYMENT_ID`); a mismatch triggers a full reload instead of a client navigation |
| 404 on JS/CSS chunks during a rolling deploy | The HTML came from one build and the asset request landed on an instance with another; each image only contains its own `.next/static` | `deploymentId` does not fix this: Next.js does not route on the `?dpl=` parameter. Inference from the docs (hashed assets are immutable): serve `/_next/static` for the current and previous builds from one shared place, a CDN bucket via `assetPrefix` or the reverse proxy |
| Different build IDs per stage | Rebuilding per environment | `generateBuildId` with a stable value such as the git hash |

Requirements for a production cache handler:

- Entries stored where every instance can reach them (Redis, S3). A `Map` in the process recreates the per-pod cache.
- Bounded size: TTL or eviction.
- Real serialization: entries contain `Buffer` and `Map` values that plain JSON cannot round-trip. Symptoms of getting it wrong: `segmentData.get is not a function`, `failed to pipe response`.
- A tag index kept in the shared store.
- Storage errors handled (timeouts, dropped connections).

`deploymentId` notes: a non-empty `NEXT_DEPLOYMENT_ID` overrides the config value. A reload on mismatch loses component state (`useState`); URL state and local storage survive. With a deployment ID set, it replaces the build ID in `'use cache'` keys, so changing it invalidates those entries.

## Reverse proxy and CDN

- Put a reverse proxy (nginx or similar) in front of the Next.js server; it absorbs malformed requests, slow connections, payload limits and rate limiting.
- **Streaming needs buffering off end to end.** For nginx, send `X-Accel-Buffering: no`. A buffering proxy or load balancer makes Suspense and Partial Prerendering deliver everything at once.
- Cache headers Next.js sets, which the CDN must respect:
  - Immutable hashed assets: `public, max-age=31536000, immutable`. Cannot be overridden.
  - Dynamically rendered pages: `private, no-cache, no-store, max-age=0, must-revalidate`.
  - Fully prerendered pages: `public`.
- `assetPrefix` moves static assets to another domain or CDN, at the cost of extra DNS and TLS setup time.

## Shutdown and background work

- Stop the server with `SIGINT` or `SIGTERM` and wait: it finishes in-flight requests and pending `after()` callbacks.
- Give the platform a drain period; the docs suggest 10 to 30 seconds. Callbacks still running when it ends are lost.
- Work that must complete does not belong in `after()`; see `app/guides/background-jobs.md`.

## What to ask before recommending anything

1. How many instances, and do they have a persistent disk?
2. Is `cacheComponents` enabled?
3. Is the same image promoted across environments, or rebuilt per environment?
4. What is in front: nginx, an ALB, a CDN? Does it buffer?
5. Rolling deploys or blue/green?

Anything not known from the project is an assumption; say so.
