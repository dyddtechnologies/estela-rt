---
name: estela-setup
description: Wire the ESTELA EIP runtime (IntegrationModule.forRoot / forRootAsync) into a NestJS app — channels, flows, activators, inbound adapters, outbound gRPC, declared contexts and error handling. Use when adding ESTELA to a NestJS project or bootstrapping message-driven features.
---

# estela-setup — adopt ESTELA in a NestJS app

## Install

```bash
# Pin an exact version from https://github.com/dyddtechnologies/estela-rt/releases
npm install https://github.com/dyddtechnologies/estela-rt/releases/download/v<version>/estela-nest-<version>.tgz
# peers: @nestjs/common/core ^10||^11, reflect-metadata, rxjs
# @nestjs/swagger ^7||^8||^11 is optional since 0.16: only setupIntegrationSwagger needs it
```

## Wire the module (global — do this once, in AppModule)

```ts
IntegrationModule.forRoot(
  {
    channels: [
      { name: 'orders.place', type: 'direct' },
      { name: 'orders.audit', type: 'queue', capacity: 10_000 },
      { name: 'inventory.reserve', type: 'direct' },
      { name: 'domain.events', type: 'pubsub' },
      { name: 'ops.fanout', type: 'fanout', bindings: ['inventory.reserve', 'billing.charge'] },
    ],
    errorChannel: 'error.channel',
    idempotency: { enabled: true },
    rabbitChannel,
    rabbitMappings: [{ queue: 'orders.q', channel: 'orders.place' }],
  },
  [PlaceOrderFlow, RouteByCountryFlow],
)
```

Options from config providers (since 0.16): `IntegrationModule.forRootAsync({ imports, inject,
useFactory, flows, graph })`. `useFactory` returns every `forRoot` option except `graph` (may be async);
`flows` and `graph` are static arguments. A factory that throws, rejects or returns `graph` fails boot
with `IntegrationConfigError` (`forRootAsync: …`, original error in `cause`). Boot log and graph are
the same as `forRoot` with the same options.

```ts
IntegrationModule.forRootAsync({
  imports: [ConfigModule],
  inject: [AppConfig],
  useFactory: (config: AppConfig) => ({
    channels: [{ name: 'orders.audit', type: 'queue', capacity: config.auditCapacity }],
    outbound: { grpc: { bindings: [/* a call may close over an injected client */] } },
  }),
  flows: [PlaceOrderFlow],
  graph: false,
})
```

## Rules while wiring

1. Inbound is declared on controller methods with `@InboundRest/@InboundGrpc/@InboundGraphQL/@InboundRabbit` — **never** as channels in `forRoot`.
2. A `direct` channel must have exactly one consumer: either ONE flow source or ONE `@ServiceActivator`. If both are needed, forward via the activator to a new channel (pattern: `orders.persist` activator → sends to `orders.country` → next flow `from('orders.country')`).
3. `error.channel` (pubsub) is auto-created; envelope shape: `{ flow? | activator?, error, causedBy }`.
4. The module is `global: true` — feature modules can inject `ChannelRegistry`, `TraceContext`, `ReplyGateway`, `ChannelGraph` without importing.
5. Init order is fixed: channels → activators (discovered) → flows (`graph.recordFlow` + attach) → Rabbit explorer.
6. Graph endpoint (`GET /integration/graph{,/mermaid}`) is mounted and open by default. For a service behind a public gateway set `graph: false` (or `graph: { allow }`, optionally with `path`); the graph stays injectable as `ChannelGraph`. Check the boot line `graph endpoint: ...`.

## gRPC command entry (one `Execute`, many commands)

```ts
const commands = new CommandCatalog([
  { name: 'harness.activate', scope: CommandScope.Organization, once: true },
  { name: 'agent.read', fields: ['agentId'], extraFields: ExtraFields.Drop },
]);

@InboundGrpc({
  channel: 'ia.execute',
  timeoutMs: 10_000,
  command: {
    catalog: commands,
    admit: ({ rawHeaders }) => bearerMatches(rawHeaders, process.env.INTERNAL_SVC_TOKEN),
    before: (call) => registry.authorize(call),      // false -> FORBIDDEN
  },
})
@GrpcMethod('IaInternal', 'Execute')
execute(request: unknown) { return request; }
```

- Each command runs on its own channel (`cmd.<name>.v<version>`); declare the channel in
  `forRoot` and put a flow or `@ServiceActivator` on it. The caller context is in message headers.
- Throw `CommandFailure(code, publicMessage)` for a business refusal; anything else answers
  `INTERNAL` "internal error". Do not catch `InboundIdempotencyInFlightError` or
  `InboundBusyError` yourself: the decorator's filter answers `ABORTED` / `RESOURCE_EXHAUSTED`.

## Wire care (`forRoot({ care })`)

```ts
IntegrationModule.forRoot({
  channels,
  care: {
    profiles: {                                     // named profiles, referenced by name anywhere
      'http-std': { patience: { eachTryMs: 2_000, totalMs: 8_000 },
                    tries: { max: 3, requireIdempotencyKey: true },
                    valve: { minCalls: 10, shutMs: 30_000 } },
      'act-std':  { extends: 'http-std', tries: false, lanes: { count: 20 } },
    },
    defaults: { 'outbound-rest': 'http-std', activator: { lanes: { count: 50 } } },
    metrics: promPort,                              // CareMetricsPort: counter / histogram / gauge
    keyHasher: (k) => createHmac('sha256', secret).update(k).digest('hex'), // HMAC, secret >= 32 bytes
    events: { channel: 'estela.care.events' },      // default; false turns it off
    triesLeft: { initial: 2 },                      // optional value for requests that arrive without one
  },
  outbound: { rest: { bindings: [{ name: 'pay.http', url, care: 'http-std' }] } },
});
```

- `forRoot({ care })` turns on tries left (`x-tries-left`), the events channel and the injectable
  `CareControl` (`valveState`, `resume`). Without it, care still runs but no tries left are read or
  sent.
- References everywhere: a profile name, an inline `Care`, `{ use: 'name', ...overrides }`
  (deep-merged once) or `false`. `defaults` keys are edges (`outbound-rest`, `activator`,
  `saga-outbound`, `flow-handle`, `flow-jump`, `flow-send`); `inbound` is refused (use
  `inbound.care`, which takes `lanes` and `pace` only).
- Invalid options fail boot with `CareConfigError` (`code`, `path`, `findings`).
- Outbound gRPC (`OutboundGrpcGateway`, injectable): `bind({ name, channel?, method, call:
  grpcUnary(client.Execute.bind(client), toMetadata), failedReply: failedCommandReply, care,
  privacy })`, then `request(name, { payload, headers: { idempotencyKey } })`. `care.patience.eachTryMs`
  is the gRPC deadline of each try (default 30 s, capped by the remaining one of the scope); tries
  only on UNAVAILABLE / DEADLINE_EXCEEDED (`tries.on` default `['transient']`) and only with an
  idempotency key. Module spellings: `outbound.grpc.{defaults,bindings}` or
  `care.defaults['outbound-grpc']` (not both). `bindGrpcOut` binds through the module gateway.
  Bindings bound after boot (e.g. in `onModuleInit`) are logged once and join the graph (since 0.16).
- Outbound gRPC per message (next release): `call(request, init, ctx)` gets the message context
  (`ctx.message`, `ctx.attempts`); `resolveCall(ctx)` picks the call function per message (client of
  its region / env), declare exactly one of `call` and `resolveCall` (a throwing resolver fails with
  `kind: 'resolve'`, no try). `niceGrpcUnary(client.method.bind(client), (e) => Metadata(e))`
  adapts a nice-grpc client. `lanes: { count, key: (ctx) => ..., maxKeys }` = one bulkhead per key
  value (LRU, default 1000 keys; not on inbound). `outbound: { grpc: { requireDeadline: true } }`
  fails boot for any binding whose `eachTryMs` resolves to 0. Behaviour change: a call inside a
  care scope gets the scope's signal (also with `eachTryMs: 0`); an outside cancel fails it as
  `kind: 'cancelled'`, code 1, no more tries, not counted by the valve.
- Shared state across replicas: `state: redisCareState(evalScript, { prefix })` on `pace` and
  `valve`. ioredis: `(s, k, a) => redis.eval(s, k.length, ...k, ...a)`; node-redis:
  `(s, k, a) => client.eval(s, { keys: [...k], arguments: [...a] })`. If Redis is down, each binding
  switches to local state (`soloPerSecond`, default `perSecond / replicas`) after
  `sharedStateWaitMs` (100) and checks again every `sharedStateCheckMs` (5000).
- A custom `valve.key` / `pace.key` with shared state needs `keyHasher`; use `keyLabel` (hashed)
  when keys may be personal data. Raw keys are never logged.
- Sagas: `new SagaRunner({ transactions, care: { profiles, defaults } })` (or a `CareEngine`)
  resolves profile names of `.outbound(..., { care })` steps.

## Wire privacy (`forRoot({ privacy })`)

The trail is everything Estela writes: logs, idempotency records, saga ledgers, wire-tap copies,
error envelopes and test captures. Privacy hides values in those copies only; handlers and remote
services still get the real message.

```ts
import { Pack, Remember, Show, envFingerprintSecret, type SealKeyProvider } from '@estela/nest';

IntegrationModule.forRoot({
  channels: [{ name: 'checkout.pay', type: 'direct', privacy: 'card' }],
  inbound: { privacy: 'card' },                                  // every inbound endpoint
  privacy: {
    packs: [Pack.SecretsV1, Pack.PersonalV1],                     // pin pack versions
    fingerprintSecret: envFingerprintSecret('ESTELA_FP_SECRET', 'ESTELA_FP_SECRET_ID'), // base64, 32+ bytes
    sealKeys: kmsSealKeys,                                        // { current(), byId(id) }, 32-byte keys
    profiles: {
      card: { fields: [{ path: '**.pan', name: 'card.pan', show: Show.Ends, showLast: 4 },
                       { path: '**.cvv', show: Show.Omitted }] },
    },
  },
});
// Endpoint records: @InboundRest({ ..., idempotency: { onDuplicate: 'replay', remember: Remember.Sealed } })
// Sagas: new SagaRunner({ ..., privacy: { engine: moduleRef.get(PrivacyEngine), remember: Remember.Sealed } })
```

- No option: 0.9.0 behaviour plus the baseline on log lines (`secrets@1`, `DEFAULT_HIDDEN_HEADERS`).
  `privacy: false` (module level only) restores the 0.9.0 log text.
- Opting in turns every durable scope it reaches to `Remember.OutcomeOnly`; request/reply
  endpoints with `onDuplicate: 'replay'` then fail boot (`OUTCOME_ONLY_REPLAY`) until they choose
  `remember`. Read the boot list of defaulted scopes. `Remember.Everything` needs `rememberReason`.
- Levels: module, `inbound.privacy`, `ChannelSpec.privacy`, endpoint/activator `privacy`,
  `SagaRunnerOptions.privacy`, outbound bindings and calls, and in flows
  `IntegrationFlow.from(source, { privacy })`, a step's and a `fanoutTo`/`jumpTo` target's
  `privacy`. `Reach.Delivery` (with `reachReason`) is valid only on a step or a target.
- Boot fails once with `PrivacyConfigError { problems, findings }`; providers that are down fail
  closed (`SealKeyUnavailableError`, retryable). Inject `PrivacyEngine` for app logs (`forLog`) and
  exception filters (`errorForTrail`).
- Custom patterns pass a boot regex-safety check; for patterns it refuses, inject a linear
  `regexEngine` (for example over `re2`, owned by the app).

## Wire sagas (TransactionPort, locks, CAS)

```ts
import {
  HopLogger, SagaRunner, classifyPostgresError, postgresAdvisoryLockPort, postgresTransitionPort,
  type SqlQueryOf,
} from '@estela/nest';

// One query function fits every adapter (no pg dependency in Estela):
const query: SqlQueryOf<EntityManager> = (m) => (sql, params) => m.query(sql, [...params]);
// pg:     (c: PoolClient) => (s, p) => c.query(s, [...p])
// Prisma: (tx) => (s, p) => tx.$queryRawUnsafe(s, ...p)

const runner = new SagaRunner<EntityManager>({
  // run() must open a NEW top-level transaction (never join an ambient one).
  transactions: { run: (work) => dataSource.transaction(work), classify: classifyPostgresError },
  ledger: pgLedger,
  locks: postgresAdvisoryLockPort({ query, defaultTimeoutMs: 5_000 }),
  logger: new HopLogger(),
  onAfterCommitError: (error, info) => metrics.increment('after_commit_failed', info),
});
const instances = postgresTransitionPort({ query, table: 'instances', stateColumn: 'status', versionColumn: 'version' });
```

Map errors at the edge: `StaleStateError` -> 409; `LockTimeoutError` / `DeadlockError` /
`SerializationError` (all `ConcurrencyError`) -> 503 with `Retry-After`. Their `message` is safe
(kind, saga, unit, attempts); the driver error in `cause` names tables and constraints, so log it,
never return it.

- Lock keys: the advisory lock port hashes `(namespace, key)` to 64 bits of SHA-256, so keys may
  include user-chosen text without letting one user collide with another's lock. Code outside
  Estela that takes the same lock uses `ADVISORY_LOCK_KEY_SQL` with `[namespace, key]`. Postgres 11+.
- A custom classifier must return exactly `'lock-timeout'`, `'deadlock'`, `'serialization'` or
  `undefined`; anything else is treated as unclassified (no retry, original error rethrown).
- Prefer `retry()` over a retry loop inside `TransactionPort.run`. If the port does re-run `work`,
  the runner resets the claim, in-process locks and afterCommit callbacks per call.

- Isolation: advisory locks protect step reads only under READ COMMITTED. The lock port throws
  `SagaUsageError` in a REPEATABLE READ transaction (its snapshot predates the lock wait); opt out
  with `allowSnapshotIsolation: true` only if steps never read what the lock guards. Under
  SERIALIZABLE, retry on `'serialization'`.
- Prisma: `classifyPostgresError` reads raw-query `meta.code` and maps the ORM-level `P2034`
  (no SQLSTATE) to `deadlock`; list both `'deadlock'` and `'serialization'` in `retry.on`.
  A bigint `versionColumn` is read from Prisma's `bigint` values. Prisma binds strings as `text`,
  so a uuid id or an enum state column needs `idType: 'uuid'` / `stateType: 'schema.enum_name'`
  on `postgresTransitionPort` (pg and TypeORM need neither).
- Ledger: a retry policy on an idempotent saga needs a ledger that writes through `tx`.
  `MemoryIdempotencyLedger` (`transactional = false`) is refused there with `SagaUsageError`.
- `maxLocksPerUnit` (default 64) caps the lock requests of one unit: raise it deliberately for
  batch keys, never from unbounded user input.

## Wire app contexts (`forRoot({ context })`, next release)

An app that keeps its own `AsyncLocalStorage` (environment, request id, caller) declares each one
as a `ContextSpec`. Estela captures it at every entry into message headers and restores it at every
dispatch, so a handler behind a `queue` still sees the right environment.

```ts
import { AsyncLocalStorage } from 'node:async_hooks';
import { IntegrationModule, type ContextSpec, type ContextValues } from '@estela/nest';

const envStore = new AsyncLocalStorage<ContextValues>();
const requestStore = new AsyncLocalStorage<ContextValues>();
const callerStore = new AsyncLocalStorage<ContextValues>();

const over = (store: AsyncLocalStorage<ContextValues>) => ({
  capture: () => store.getStore(),
  restore: <T>(values: ContextValues, fn: () => T) => store.run({ ...values }, fn),
});

const contexts: ContextSpec[] = [
  // A dispatch without x-env fails with ContextMissingError before the handler runs.
  { name: 'env', headers: ['x-env'], required: true, wire: { 'x-env': 'x-env' }, ...over(envStore) },
  // The app owns the correlation: new messages and outbound x-correlation-id take this value.
  { name: 'request', headers: ['x-request-id'], correlationId: (v) => v['x-request-id'], ...over(requestStore) },
  // Hidden in every trail writer, also with privacy: false; the delivered message keeps it.
  { name: 'caller', headers: ['x-caller-token'], sensitive: true, ...over(callerStore) },
];

IntegrationModule.forRoot({
  context: contexts,
  channels: [
    { name: 'orders.in', type: 'direct' },                         // direct: 'all' by default
    { name: 'orders.work', type: 'queue', context: 'all' },
    { name: 'orders.audit', type: 'pubsub', context: ['request'] }, // only some contexts
    { name: 'metrics', type: 'queue', context: 'none' },           // never restored
  ],
});
```

- Rule: with `forRoot({ context })`, every non-`direct` channel declares `context` (`'all'`, a list
  of context names or `'none'`); boot fails with `ContextConfigError` otherwise. Duplicate names,
  a header two contexts share, a reserved header, an unknown name in a channel's list or two
  `correlationId` owners fail boot too.
- Entries (`registry.send`, inbound REST/gRPC/GraphQL/Rabbit, reply gateway, outbound `request`,
  `SagaRunner.run`) call each `capture()`; a header the message already carries is kept. A
  `capture()` that throws or returns a bad value fails the entry with `ContextCaptureError`.
- Every dispatch (activators, flow steps, outbound bindings incl. `resolveCall` and care keys, saga
  steps) runs inside `restore(values)`; a `restore` that throws fails it with `ContextRestoreError`
  before the handler. `context: 'none'` skips `restore` and keeps the headers on the message.
- Context headers are reserved: a flow `headers` step and `carryHeaders` targets refuse them.
- Context headers never reach gRPC metadata or HTTP headers, except those named in `wire`.
- Values longer than `contextLimits.maxValueLength` (default 1024 UTF-16 code units) are refused.
- Boot logs `context: <name> headers [<h>] (required) (sensitive: <h>)`, never a value.
- Sagas: `new SagaRunner({ transactions, context: registry.context })` restores the contexts
  captured at the start in every step, compensation and `afterCommit`.
- Tests: `testContext(name, headers, options)` from `@estela/nest/testing` (see estela-testing).

## Verify adoption

- `moduleRef.get(ChannelRegistry).get('error.channel')` exists.
- `ChannelGraph.snapshot(registry)` shows your channels/flows/activators.
- Send a message through the entry channel; the flow runs end-to-end.
