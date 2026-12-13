# Production: shutdown, health, logging, observability

Source: docs.nestjs.com `fundamentals/lifecycle-events`, `faq/keep-alive-connections`, `reliability/terminus`, `migration`, `observability/overview` at commit `1c631a3` (2026-12-11).

## Graceful shutdown

- `app.enableShutdownHooks()` is required for `onModuleDestroy`, `beforeApplicationShutdown` and `onApplicationShutdown` to run on `SIGTERM`. It is off by default because the listeners consume resources.
- Without it, a container stop kills the process with leases held, relays mid-claim and health checks still green.
- **v12:** the Express adapter drains in-flight requests on shutdown.
- By default the HTTP adapters wait for responses to finish before closing. Keep-alive connections can hold the process open; `forceCloseConnections: true` in `NestFactory.create()` closes them. Most apps do not need it; the symptom is an app that does not exit (often in `--watch`). On Fastify the application option needs v12.1 or later.
- Microservice transports with `gracefulShutdown` let in-flight requests and events finish before `onApplicationShutdown()`.
- Close external clients (Redis, pools) in `onApplicationShutdown()`, after the packages that use them have released their work in the earlier phases.

## Health checks (Terminus)

Two endpoints, two questions:

- **Liveness**: is the process broken? Failing it restarts the container. Do not check dependencies here: a restart does not repair a database that is down.
- **Readiness**: can it serve requests now? Failing it stops traffic. Check only dependencies the app cannot work without.

`gracefulShutdownTimeoutMs` (default 0): on `SIGTERM` the health check reports `shutting_down` with 503 while in-flight requests finish for that long. Set it slightly above the orchestrator's readiness interval. It applies to `SIGTERM` only, and needs shutdown hooks enabled.

### v12 indicator API

The legacy API (`extends HealthIndicator`, `throw new HealthCheckError`) was removed.

- Inject `HealthIndicatorService`; get an indicator with `.check(key)`.
- Return `indicator.up()` / `indicator.down()` explicitly, or wrap an operation with `.attempt(() => ...)`, which reports `down` when it throws.
- An error thrown from an indicator built with `up()` / `down()` is treated as a bug: the whole check aborts with 500 instead of 503.
- `timeout` on the built-in database, microservice and gRPC indicators is deprecated; chain `.withTimeout(ms)`.
- `HttpHealthIndicator` (needs `@nestjs/axios`) is deprecated; use `FetchHealthIndicator`.

## Logging (v12)

`ConsoleLogger` treats plain objects after the message as structured params on the same entry:

```typescript
logger.log('User created', { userId: 1 });
```

In JSON mode they nest under `params`, or spread into the root with `flattenParams`. On by default in v12; `structuredParams: false` restores v11 behaviour. Check log parsers and alerts that depended on the old shape after upgrading.

## Observability

- `@nestjs/observe` (0.3.x on 2026-12-13, pre-1.0) attaches through the `instrument` option of `NestFactory.create()` (available since `@nestjs/core` 11.1.4), so it sees every controller, provider, resolver and queue consumer without process-wide patching.
- It is a hosted product with an `appKey` / `appSecret` and metered plans (a free tier exists). Adopting it is a vendor decision, not a code change; do not add it to a project unasked.
- It is not a replacement for OpenTelemetry and can run beside it (`observability/opentelemetry`). If the project already exports OTel, keep that.

## Config (v12)

`@nestjs/config` validation moved from Joi-specific to Standard Schema:

- `validationSchema` accepts any Standard Schema library (Zod, Valibot, ArkType).
- Existing Joi schemas work with **Joi v18 or later**.
- Library-specific options move from `validationOptions` to `validationOptions.libraryOptions`.

## Deployment basics the docs insist on

- Build (`npm run build`), then run the compiled entry point: `NODE_ENV=production node dist/main.js`. `nest start` also works; it is the same command with a `nest build` in front, so it needs the CLI and the sources in the image.
- `.ts` files in the project root that `tsconfig.json` compiles change the output layout: the entry point becomes `dist/src/main.js`.
- Do not hardcode secrets; environment variables or a secrets manager.
- State kept in process memory (breakers, in-memory stores, caches) is per instance. Every "works on one instance" feature needs a shared store before scaling out.
