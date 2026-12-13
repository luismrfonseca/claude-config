# Dependency injection and scopes

Source: docs.nestjs.com `fundamentals/provider-scopes`, `fundamentals/circular-dependency`, `fundamentals/lifecycle-events`, `faq/errors`, `migration` at commit `1c631a3` (2026-12-11).

## Scopes

| Scope | Instances | Use when |
|---|---|---|
| `DEFAULT` (singleton) | One per application | Almost always |
| `REQUEST` | One per incoming request | The instance itself must hold per-request state |
| `TRANSIENT` | One per consumer | Each injector needs its own instance (e.g. a logger that knows its host class) |

Facts that drive the decision:

- **Request scope bubbles up.** If `CatsService` is request-scoped, the controller that injects it becomes request-scoped too. Providers that `CatsService` depends on do not.
- **Injecting `REQUEST` makes a provider request-scoped**, and that cannot be turned off.
- **Transient scope does not bubble.** A singleton that injects a transient provider gets its own instance and stays a singleton.
- **Cost.** Every request re-instantiates the request-scoped chain. The docs' guidance is that a well-designed app should not lose more than about 5% latency; a request-scoped provider near the root of the graph (a data source, a logger) breaks that, because most of the app inherits the scope.
- **Lifecycle hooks do not run on request-scoped classes.** `onModuleInit` and the shutdown hooks are tied to the application lifecycle.
- **Some things must be singletons**: Passport strategies and cron controllers.
- **WebSocket gateways (v12)** support request-scoped providers; the scope is the socket connection, not the message.

## Per-request values without request scope

Most request-scoped providers exist only to read the current user, tenant or locale. An `AsyncLocalStorage` store gives the same access from singletons, and works in HTTP handlers, message handlers and queue jobs alike.

Options, in the order the docs present them: a custom ALS wrapper set in middleware, the store kept by `@nestjs/observe` if the app already uses it (`TracerService.setAttribute()` / `getAttribute()`), or the community `nestjs-cls` package.

Caveat: an implicit context hides the data flow. Keep the store small.

## Durable providers (multi-tenant)

When a request-scoped "data source per tenant" would make most of the app request-scoped, a durable provider builds one DI sub-tree per tenant instead of per request.

- Register a `ContextIdStrategy` with `ContextIdFactory.apply()` before the first request; it maps a request to a tenant sub-tree.
- Mark providers `@Injectable({ scope: Scope.REQUEST, durable: true })`. The `durable` flag is only read on providers explicitly declared `Scope.REQUEST`.
- Durability bubbles up like request scope.
- The docs warn this is not ideal for a large number of tenants: each tenant keeps a live sub-tree.

Decision: few tenants with isolated data sources, durable providers. For many tenants the docs only say durable providers are not ideal; a singleton that resolves the connection per call from the ALS store is the inference that follows, not something the docs prescribe.

## Circular dependencies

Order of preference: restructure, then `ModuleRef` on one side, then `forwardRef()` on both sides.

- **Barrel files cause cycles.** Do not import a module's classes through its own `index.ts` from inside that directory. Avoid barrels for module and provider classes.
- **`forwardRef()` gives no instantiation order.** Do not depend on which constructor runs first.
- **`forwardRef()` injects a placeholder.** Nest creates it before the constructor runs and copies properties onto it. The class cannot use `#private` fields, and `this` captured in the constructor (an event listener, a timer) refers to an object the rest of the app never receives. This applies even when `forwardRef()` is only there to fix import order.
- **Cycles plus `Scope.REQUEST`** can produce undefined dependencies.

## "Nest can't resolve dependencies of X (?)"

Two shapes of the message, two sets of causes.

**The token is named** (`argument <token> at index [n] is available in the <module> module`):

1. The provider is not in `providers` of the module that uses it, and no imported module exports it.
2. The provider injects itself. Self-injection is not allowed; the token then equals the provider.
3. Monorepo, and the token is `ModuleRef`: two copies of `@nestjs/core` are loaded (a nested `node_modules`). Deduplicate or stop hoisting from splitting it.

**The token is missing** (`argument at index [n] is available in the current module`): the dependency resolved to `undefined` or `Object` at runtime.

1. A circular file import: two files import each other (often through a barrel, or a token constant declared in the module file).
2. Injecting by a type or an interface. They do not exist at runtime; inject the class or a custom token with `@Inject()`.
3. `import type` on an injectable class. Import the class itself.

v12 only: a subclass that redeclares the constructor without repeating `@Optional()` now throws here (see below).

## Lifecycle hooks

| Hook | When |
|---|---|
| `onModuleInit()` | Host module's dependencies resolved |
| `onApplicationBootstrap()` | All modules initialized, before listening |
| `onModuleDestroy()` | After a termination signal |
| `beforeApplicationShutdown()` | After all `onModuleDestroy()` finish; connections close after it |
| `onApplicationShutdown()` | After connections close |

- Init hooks run module by module, deepest imports and global modules first, root last. Shutdown hooks run in reverse.
- The three shutdown hooks only fire on `app.close()`, or on a signal when `app.enableShutdownHooks()` was called.
- `SIGTERM` never works on Windows.

## v12 changes that affect DI

- **Hook ordering** is now by component hierarchy level. If code relied on a specific order between related providers, re-check it after upgrading.
- **`@Optional()` is read from the class that declares the constructor.** A subclass that declares its own constructor must repeat the marker, or Nest throws `UnknownDependenciesException` where v11 injected `undefined`. From 12.1, a subclass without its own constructor keeps the parent's markers (12.0.x dropped them).
