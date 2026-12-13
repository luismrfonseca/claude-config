# Upgrading v11 to v12

Source: docs.nestjs.com `migration`, `faq/versions` at commit `1c631a3` (2026-12-11). v12.0.0 was released in August 2026; `@nestjs/core` was at 12.6.3 on 2026-12-13.

## Procedure

1. On a major older than v11, get to v11 first (`docs.nestjs.com/v11/migration-guide`). `nest upgrade` does not run on older projects.
2. Upgrade the CLI first; the upgrade command ships with it:
   ```bash
   npm i -g @nestjs/cli@latest @nestjs/schematics@latest
   npm i -D @nestjs/cli@latest @nestjs/schematics@latest typescript@^6
   ```
   If npm reports a peer conflict, the lockfile probably pins an old `ts-jest` or `typescript-eslint`: `npm update ts-jest typescript-eslint`, then retry.
3. `nest upgrade --dry-run` to read the report, then `nest upgrade`.
4. Run the test suite and go through the behaviour changes below. The command cannot migrate those.

`nest upgrade` moves every `@nestjs/*` package to its v12 major together, bumps TypeScript to 6 and Jest to 30, and applies the mechanical changes: `nest-cli.json` webpack options, GraphQL `playground` and subscriptions transport, the NATS package swap, `@nestjs/config` validation options. It leaves the module format alone.

## Node.js floors

| Doing | Minimum |
|---|---|
| Running a Nest 12 app | 20.19+, or 22.12+ on the 22.x line (21.x unsupported) |
| `nest new` / `generate` / `upgrade` | 22.22.3+, 24.15+, or 26+ |
| Jest loading the ESM-only v12 packages | 24.9+ (older fails with `ERR_REQUIRE_ASYNC_MODULE`) |

- The v12 packages are ESM-only; a CommonJS app consumes them through `require(esm)`, which is why the floor exists.
- **AWS Lambda disables `require(esm)`** on its Node.js 20, 22 and 24 runtimes. A CommonJS Nest 12 app needs `NODE_OPTIONS=--experimental-require-module` (append to existing flags).
- The simplest way to satisfy everything is the latest active LTS. 20.19 runs the app but not the CLI generators.

## Jest or Vitest

`@nestjs/testing` is runner-agnostic and unchanged. Staying on Jest is allowed but needs Node.js 24.9+ for the test run. New ESM projects scaffold with Vitest; CommonJS projects with Jest. Migrating the runner is a separate decision from upgrading.

## Behaviour changes to review by hand

| Area | Change | Action |
|---|---|---|
| Lifecycle hooks | Called by component hierarchy level | Re-check init/teardown code and tests that assumed an order |
| `@Optional()` | Read from the class declaring the constructor | Repeat it in subclasses that redeclare the constructor |
| Terminus | Legacy `HealthIndicator` / `HealthCheckError` removed | Move to `HealthIndicatorService` |
| `@nestjs/config` | Standard Schema validation | Joi >= 18; options under `validationOptions.libraryOptions` |
| Logger | Objects after the message become structured params | Check log pipelines; `structuredParams: false` to keep v11 output |
| GraphQL | GraphiQL is the default IDE; `subscriptions-transport-ws` removed | Use `graphql-ws`; `graphiql` takes an options object |
| NATS | Targets NATS v3 | Replace `nats` with `@nats-io/transport-node`; custom deserializers receive the message object, read with `msg.json()` |
| Pipes | Stricter `transform` signatures; `ArgumentMetadata` is generic | Adjust hand-written pipe types |
| CLI | Webpack flags deprecated; Rspack default for monorepos; `angular` schematic removed | `--builder rspack` over time |
| HTTP adapters | Error mapping reworked; Express drains in-flight requests on shutdown | Verify error responses with tests |

## New, opt-in

- `@Body({ schema })`, `@Query({ schema })`, `@Param('id', { schema })` with `StandardSchemaValidationPipe`; `StandardSchemaSerializerInterceptor`.
- `routeConflictPolicy` and `routeResolutionStrategy` (see `request-pipeline.md`).
- `errorCode` on HTTP exceptions; `errorFormat` on `ValidationPipe`.
- `GrpcExceptionFilter` and status-specific gRPC exceptions.
- RegExp patterns for `@MessagePattern()` / `@EventPattern()` on Kafka.
- Request-scoped WebSocket gateways; disconnect reason in `handleDisconnect`.
- `nest build --parallel` with `--all`, `--emit-declarations`, `--no-type-check`, `--silent`; `bun` as a package manager.
- `@nestjs/observe` (see `production.md`).

## Moving your own code to ESM (optional)

Not part of the upgrade. If the project chooses to:

1. Add `"type": "module"` to `package.json`. That is the switch.
2. `tsconfig.json` needs `"module": "nodenext"` and `"moduleResolution": "nodenext"`. Projects from `@nestjs/schematics` 11.0.6+ already have them; older ones need both plus `resolvePackageJsonExports` and a modern `target`.
3. Relative imports need the `.js` extension (`./app.module.js`), even from `.ts` sources.
4. `__dirname` / `__filename` become `import.meta.dirname` / `import.meta.filename`; `require()` needs `createRequire(import.meta.url)`.

With `nodenext`, adding `"type": "module"` changes how every file is emitted at once. Expect to fix all import extensions in the same pass, not incrementally.

Doc samples use ESM conventions. For a CommonJS project: drop the `.js` extensions, keep `__dirname`, and call `bootstrap()` without top-level `await`.
