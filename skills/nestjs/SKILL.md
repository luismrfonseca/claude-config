---
name: nestjs
description: Decision rules and verified gotchas for NestJS backends, checked against the official docs for v12 (ESM core, Standard Schema validation, `nest upgrade`, and the first-party reliability packages for idempotency, locks, outbox, resilience and workflows). Use whenever the task touches a NestJS codebase and involves a choice or a risk - where a piece of logic belongs (middleware vs guard vs interceptor vs pipe vs filter), request-scoped vs singleton providers, multi-tenancy, circular dependencies, validation and serialization approach, graceful shutdown and health checks, cron jobs running on several instances, retries and double charges, publishing events reliably, or upgrading from v11 to v12. Also use when the user says "Nest can't resolve dependencies", "which decorator do I use", "my cron runs three times", or asks how to do something "the Nest way". Skip it for plain TypeScript questions with no framework decision in them.
---

# NestJS: decisions and gotchas

Verified against the docs.nestjs.com source at commit `1c631a3` (2026-12-11) and `@nestjs/core` 12.6.3. The framework moved a lot in v12 (August 2026); what you remember is probably v11.

## First, find out which Nest you are in

1. Read `@nestjs/core` in the project's `package.json`. Everything marked **v12** below does not exist on v11.
2. On v11 or older, use the matching docs (`docs.nestjs.com/v11`, `/v10`, ...) and say so in the answer.
3. Check `"type"` in `package.json`: a v12 app can stay CommonJS. Do not convert a project to ESM as a side effect of another task.
4. When this file and the project's installed version disagree, the installed version wins. Read the official doc page for the exact API before writing code that uses a v12 feature.

## Where does this logic go?

A request passes through middleware, then guards, then interceptors, then pipes, then the handler, then back out through interceptors. Exception filters run only on an uncaught exception.

| You need to... | Put it in | Why not the neighbour |
|---|---|---|
| Parse or attach something to every request before routing matters (request id, raw body, tenant from host) | Middleware | It cannot know which handler will run, so it cannot read route metadata |
| Decide whether this handler may run (authentication result, roles, permissions) | Guard | Guards get the `ExecutionContext`, so they can read decorators on the handler |
| Wrap the handler: timing, response mapping, caching, turning thrown errors into other errors | Interceptor | Only interceptors see both sides of the call |
| Validate or transform one argument of the handler | Pipe | Runs after guards, so unauthenticated callers never reach validation |
| Turn an uncaught exception into a response | Exception filter | Does not run for errors you caught yourself |

Rules that are easy to get wrong:

- Filters resolve from the lowest level up (route, controller, global) and an exception is handled by exactly one of them. Use inheritance, not chaining.
- An exception thrown in middleware only reaches **global** filters, because no handler has been selected yet.
- Parameter pipes run from the last parameter to the first.
- Interceptors unwind in reverse on the way out (route, controller, global).
- Register global enhancers through `APP_GUARD` / `APP_INTERCEPTOR` / `APP_PIPE` / `APP_FILTER` when they need injection. To override one in a test, register it with `useExisting` instead of `useClass`.

Details and the full order: `references/request-pipeline.md`.

## Provider scope

- Singleton is the default and the recommendation. A request-scoped provider makes every consumer above it request-scoped, up to the controller.
- If the only reason for request scope is to read a per-request value (user, tenant, locale), use `AsyncLocalStorage` instead and keep everything singleton.
- Lifecycle hooks do not run on request-scoped classes. Passport strategies and cron controllers must stay singleton.
- Multi-tenant with a bounded number of tenants: durable providers. Not a fit for a large number of tenants.
- Circular dependency: remove the cycle first. Barrel files (`index.ts`) are a common hidden cause. `forwardRef()` has real side effects.

Details: `references/di-and-scopes.md`.

## Validation and serialization (v12)

| Project style | Validate with | Serialize with |
|---|---|---|
| Class-based DTOs with decorators | `ValidationPipe` (still supported, not deprecated) | `ClassSerializerInterceptor` |
| Schema-first (Zod, Valibot, ArkType) | `@Body({ schema })` + `StandardSchemaValidationPipe` | `StandardSchemaSerializerInterceptor` + `@SerializeOptions({ schema })` |

Follow what the project already uses. The `schema` option alone only attaches metadata; nothing is validated until the pipe is registered.

## Running more than one instance

Before hand-rolling any of these, check whether the first-party package fits. All five are v1.0.0. Idempotency, locks, outbox and workflows keep their state in a store on the application's database (or Redis where offered) and refuse to start in production without one. Resilience keeps breaker and bulkhead state per process.

| Symptom | Package | Not a fix |
|---|---|---|
| A retried POST charges twice | `@nestjs/idempotency` (`@Idempotent()`) | A status check alone: two concurrent requests both pass it |
| `@Cron()` fires on every instance | `@nestjs/locks` (`@OnOneInstance()`, `@WithoutOverlapping()`) | A `RUN_JOBS=true` instance (rolling deploys run two), a bare Redis `SET NX` (no fencing) |
| Event lost or duplicated between DB write and publish | `@nestjs/outbox` | `emit()` after save, `EventEmitter2`, the CQRS `EventBus`: all publish from memory |
| A slow dependency ties up handlers | `@nestjs/resilience` (retry, timeout, breaker, bulkhead, fallback) | Retries at several layers at once |
| A process that waits hours or days and must survive deploys | `@nestjs/workflows` | A CQRS saga (loses in-flight state on restart) |

Details, the production checklists and when a plain BullMQ job is enough: `references/reliability.md`.

## Shutdown and health

- Shutdown hooks are off by default. Call `app.enableShutdownHooks()` or `SIGTERM` runs none of them. The locks, outbox and Terminus packages all depend on it.
- Liveness checks the process only. Readiness checks the dependencies the app cannot work without.
- Custom Terminus indicators on v12 return `up()` / `down()` or use `attempt()`. Throwing is treated as a bug and returns 500, not 503.

Details: `references/production.md`.

## Upgrading v11 to v12

Upgrade the global CLI first, run `nest upgrade --dry-run`, then `nest upgrade`. Moving your own code to ESM is optional and separate. Full list of behaviour changes, Node.js floors and the Jest caveat: `references/v12-migration.md`.

## Writing the answer

- Say which Nest major the advice applies to.
- Name the mechanism and the reason, not the doc page. The commit and chapter references in these files are for checking, not for the deliverable.
- Anything about the user's project you did not read in their code is an assumption; label it.
- Code inside the Velvet Med `domain-service` follows `domain-architect`, `auth-rbac` and `erp-integration` where those apply. General reliability principles (SLOs, retry budgets) are in `sre-reliability`; this skill covers how NestJS implements them.
