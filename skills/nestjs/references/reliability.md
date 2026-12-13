# First-party reliability packages

Source: docs.nestjs.com `reliability/idempotency`, `reliability/locks`, `reliability/outbox`, `reliability/resilience`, `reliability/workflows` at commit `1c631a3` (2026-12-11). Package versions on npm on 2026-12-13: all five at 1.0.0. These are new; read the chapter before adopting one, and check the version in the project.

Idempotency, locks, outbox and workflows keep state in a store on the application's database (Redis is also offered for idempotency and locks). With `NODE_ENV=production` and no store registered, startup fails unless `allowInMemoryStorage: true` is set. Each of the four has a contract test suite to run against your store in CI. Resilience has no store: its state is per process.

## Which one

| Problem | Package | Core API |
|---|---|---|
| Client retries a request whose response was lost | `@nestjs/idempotency` | `@Idempotent()`, `Idempotency-Key` header |
| A scheduled job or critical section must run on one instance | `@nestjs/locks` | `@OnOneInstance()`, `@WithoutOverlapping()`, leases, fencing tokens |
| An event must be published if and only if the data was saved | `@nestjs/outbox` | `Outbox.add()` in the same transaction, relay, consumer inbox |
| A dependency is slow or down | `@nestjs/resilience` | retry, timeout, circuit breaker, bulkhead, fallback as decorators |
| A multi-step process waits hours or days | `@nestjs/workflows` | journaled steps, durable waits and timers, compensation |

## Idempotency

What it fixes: a retry that arrives after the first request finished (client gets an error for a payment that went through) and a retry that arrives while the first is still running (both pass the "still pending?" check, double charge).

Rules from the production checklist that are easy to miss:

- Register a shared store even for a single instance. In-memory records die on every deploy.
- With Redis, set `maxmemory-policy noeviction`. Every record has a TTL, so `volatile-*` policies would evict them too.
- Set `required: true` on endpoints that move money.
- Set `scope` on client-facing endpoints, or one user's key can replay another user's response.
- **Interceptor order.** The idempotency interceptor must sit outside your other global interceptors. `APP_INTERCEPTOR` providers of the root module register before those of imported modules, so they wrap it. The module refuses to start when one of them is `ClassSerializerInterceptor`, because a replay would send fields `@Exclude()` hides. Register those with `app.useGlobalInterceptors()` or in a module imported after `IdempotencyModule`.
- Keep `ttl` above the client's retry window.
- Pass the payment provider a key derived from the user id and the idempotency key.
- **Keep the state check in the service too.** A key deduplicates retries of one attempt; two taps with two keys are two attempts. Use a conditional update.
- For browsers: add `Idempotency-Key` to CORS `allowedHeaders`, and `Idempotent-Replayed` and `Retry-After` to `exposedHeaders`.

## Locks

Why the usual fixes fail:

- `RUN_JOBS=true` on one instance: a rolling deploy runs two for a minute, or the job instance is the one that dies.
- Redis `SET NX` at the top of the job: a holder that pauses past the TTL (GC, partition) wakes up and finishes believing it still holds the key.
- `waitForCompletion: true` on `@Cron()`: prevents self-overlap on one instance only.

What the package adds: a renewed lease, an `AbortSignal` that fires when the lease is lost, and a fencing token that grows with every acquisition so a stale holder's write can be refused.

Checklist highlights:

- Set an explicit `key` on jobs that must never run twice, so a rename does not change it during a rolling deploy.
- `ttl` around 30 s fits most jobs; renewals go out every `ttl / 3`.
- Missed ticks are not caught up. Write jobs that do what is due, not what the tick was for.
- Pass `LocksContext.signal` to what the job calls; fence irreversible writes with `LocksContext.fencingToken` in the same statement.
- Call `app.enableShutdownHooks()` so a deploy hands leases over instead of letting them expire.
- Alert on `lock-lost`.

## Outbox

The dual-write problem: saving and publishing are two writes to two systems. `ClientProxy.emit()`, `EventEmitter2` and the CQRS `EventBus` all publish from memory and all have it.

Delivery is **at least once**; consumers keep an inbox of processed message ids.

| Situation | Outcome |
|---|---|
| Transaction rolls back | Message never existed |
| Transaction commits | Published eventually, or dead-lettered with its error history |
| Relay dies after publishing, before recording | Published twice; inbox drops the duplicate |
| Messages share a `key` | Published in the order added; a retrying message holds back the rest of its key |
| Message dead-lettered | Its key unblocks; later messages overtake it |
| TCP, Redis or core NATS transport | "Published" means the bytes left the process; a consumer crash after that loses the message |

Checklist highlights:

- For events you cannot lose, use a transport whose broker acknowledges receipt: Kafka, RabbitMQ with publisher confirms, NATS JetStream.
- Never keep the outbox in memory or in a file database on the container's disk.
- Apply the store's migrations before the new version starts; in production the store does not migrate at startup.
- On PostgreSQL the store requires READ COMMITTED and refuses a stricter default at startup.
- Keep `consumer` names stable; inbox entries are keyed by them.
- Nothing prunes inboxes for you. Schedule `inbox.prune()` with a window longer than any redelivery.
- Keep transactions that call `outbox.add()` short: same-key adds take turns. Prisma interactive transactions time out after 5 s by default.
- Version payloads; a message from the previous release can arrive after a deploy.
- Protect dead-letter routes; they expose full payloads.

## Resilience

Decorators apply at entrypoints (controllers, resolvers, message handlers, gateways); the same settings exist as policy objects for services. Over HTTP a timeout answers 504 and an open breaker answers 503 with `Retry-After`.

Checklist highlights:

- Budget time end to end: per-attempt time x attempts + backoff must fit inside the client's and the load balancer's timeout.
- Retry at one layer. Turn off retries in SDKs and HTTP clients underneath.
- Set `idempotent: true` only when a second run in the same request is harmless.
- Pass the signal to every I/O call, or timed-out work keeps running.
- Give every breaker a timeout; a breaker only learns from calls that finish.
- **State is per process.** Each instance has its own breakers, bulkheads and outbound rate limits; a rate limit of N allows N per instance.
- A fallback must never call the dependency it stands in for.
- Import `ResilienceModule` once in the root module, and `IdempotencyModule` before it.

## Workflows, queue or saga

| Need | Use |
|---|---|
| One unit of background work, with concurrency, rate limits, priorities, delays | BullMQ |
| A single delayed action ("cancel if unpaid in an hour") | A delayed BullMQ job plus a status column |
| React to events inside one process, losing in-flight state on restart is acceptable | CQRS saga |
| Several steps, waits of hours or days, must survive deploys, must undo completed steps | `@nestjs/workflows` |

A workflow instance is a row in the application's database, so starting one can be part of the transaction that saves the order (`start()` takes a `transaction` option). A job queue writes through its own connection, so save-then-enqueue is a dual write.

How it runs: the workflow is one `async` method; each side effect is a journaled step. After a restart the method runs again from the top and completed steps return their recorded results. Deploying a changed workflow while instances are parked needs care; read "Deploy changes safely" in the chapter first.
