# Request pipeline

Source: docs.nestjs.com `faq/request-lifecycle`, `guards`, `controllers`, `exception-filters`, `fundamentals/unit-testing` at commit `1c631a3` (2026-12-11).

## Order

1. Incoming request
2. Middleware: globally bound (`app.use()`), then module-bound
3. Guards: global, controller, route
4. Interceptors, inbound: global, controller, route
5. Pipes: global, controller, route, then route parameters
6. Handler, then services
7. Interceptors, outbound: route, controller, global
8. Exception filters, only on an uncaught exception: route, controller, global
9. Response

Module-bound middleware order across modules: global modules (`@Global()`) first, then the root module, then the others by distance from the root in the import graph.

## What each stage can and cannot do

| Stage | Sees | Cannot |
|---|---|---|
| Middleware | Raw request and response | Know which handler will run; read handler metadata |
| Guard | `ExecutionContext` (handler, class, decorators) | Transform arguments or the response |
| Interceptor | Before and after the handler, the response stream, errors via `catchError` | Run before guards |
| Pipe | One argument and its metadata | See the whole request context cheaply |
| Filter | The uncaught exception and the `ArgumentsHost` | Pass the exception on to another filter |

Guards exist because middleware is context-blind: authorization usually needs to know what is about to run.

## Rules that surprise people

- **Filters go lowest-first and do not chain.** A route-level filter that catches an exception hides it from controller and global filters. To share behaviour, inherit.
- **Middleware exceptions reach only global filters.** No handler is selected yet, so route and controller filters do not apply.
- **Caught exceptions never reach a filter.** A `try/catch` in your code means the filter does not run.
- **Parameter pipes run last parameter first.** With `(@Body() body, @Param() params, @Query() query)`, a controller-level pipe processes `query`, then `params`, then `body`.
- **Errors from pipes, controllers and services are visible to interceptors** through `catchError`.
- **Routing picks the handler before any pipe runs.** `ParseIntPipe` on `@Get(':id')` does not stop `:id` from capturing `/users/me`.

## Route conflicts (v12)

Nest registers routes in declaration order. On Express, `@Get(':id')` declared before `@Get('me')` silently shadows it; the app boots without a warning.

v12 adds two opt-in `NestApplicationOptions`, both defaulting to the old behaviour:

```typescript
const app = await NestFactory.create(AppModule, {
  routeConflictPolicy: { duplicate: 'error', shadow: 'warn' },
  routeResolutionStrategy: 'specificity',
});
```

- `routeConflictPolicy`: per kind (`duplicate`, `shadow`), `'off'` | `'warn'` | `'error'`. With `'error'` all conflicts are reported together at init.
- `routeResolutionStrategy: 'specificity'`: literal segments register before parametric ones, which register before wildcards.

For a new v12 app, turning both on is cheap. For an existing app, start with `'warn'`: `'error'` can stop a boot that worked yesterday.

## Global enhancers and tests

- `app.useGlobalGuards()` and friends cannot inject dependencies. Register through `APP_GUARD` / `APP_INTERCEPTOR` / `APP_PIPE` / `APP_FILTER` in a module when the enhancer needs DI.
- To make such an enhancer overridable in tests, register the class as a normal provider and point the token at it:

```typescript
providers: [
  { provide: APP_GUARD, useExisting: JwtAuthGuard },
  JwtAuthGuard,
]
```

  then `overrideProvider(JwtAuthGuard)` works in the `TestingModule`. With `useClass` it does not.
- Global interceptors run in registration order, and `APP_INTERCEPTOR` providers of the root module register before those of imported modules. This matters for interceptors that must sit outermost or innermost (see the idempotency note in `reliability.md`).

## Errors clients can branch on (v12)

`HttpExceptionOptions` accepts `errorCode`, serialized into the response body:

```typescript
throw new BadRequestException('Password is too weak', { errorCode: 'WEAK_PASSWORD' });
```

Use it when several failures share a status code. It replaces ad hoc `code` fields and message parsing.

`ValidationPipe` also gains `errorFormat` (`'list'` or `'grouped'`) for the shape of validation errors.
