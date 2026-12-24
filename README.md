<div align="center">
  <img src="assets/estela-banner.svg" alt="ESTELA — Enterprise Integration Patterns runtime for NestJS" width="100%" />

  **Enterprise Integration Patterns for NestJS, with Spring Integration semantics and native to Node.**<br/>
  *The flow talks to channels, not to classes.*

  [![release](https://img.shields.io/github/v/release/dyddtechnologies/estela-rt?label=release&color=7c3aed)](https://github.com/dyddtechnologies/estela-rt/releases/latest)
  [![downloads](https://img.shields.io/github/downloads/dyddtechnologies/estela-rt/total?color=0ea5e9)](https://github.com/dyddtechnologies/estela-rt/releases)
  [![Node](https://img.shields.io/badge/node-%E2%89%A518-339933?logo=node.js&logoColor=white)](#-requirements)
  [![NestJS](https://img.shields.io/badge/NestJS-10%20%7C%2011-E0234E?logo=nestjs&logoColor=white)](#-requirements)
  [![TypeScript](https://img.shields.io/badge/TypeScript-ready-3178C6?logo=typescript&logoColor=white)](#-entry-points)
  [![license](https://img.shields.io/badge/license-commercial-blue)](#-license)
  [![D&DD Tech](https://img.shields.io/badge/by-D%26DD%20Tech-0A66C2)](https://www.dyddtech.com)

  **English** · [Español](./README.es.md)

  [Install](#-install) · [Quick start](#-quick-start-5-minutes) · [What you get](#-what-you-get) · [Channels](#-channels) · [Flow DSL](#-flow-dsl) · [gRPC](#-outbound-grpc-per-message) · [Contexts](#-declared-contexts) · [Observability](#-observability) · [Testing](#-testing) · [Upgrade](#-upgrading) · [FAQ](#-faq)
</div>

---

> **Estela** *(Spanish for "trail", the wake a comet leaves behind)*. Every message that travels through the runtime leaves a
> trail: a `traceId`, a `spanId` and a `history` of hops. Every hop is a point on that trail.

## ✨ What you get

| | |
|---|---|
| 📨 **4 channel types with real EIP semantics** | `direct` · `queue` · `pubsub` · `fanout`, all in memory. Brokers plug in as ports. |
| 🧩 **A fluent flow DSL** | `filter → transform → wireTap → fanoutTo → jumpTo → publish → route → to → reply` |
| 🔁 **Request/reply** | Ephemeral reply channels and race-free timeouts. |
| 🛰 **Inbound adapters** | REST · gRPC · RabbitMQ · GraphQL, **declared on your controllers**. |
| 🔭 **Tracing** | `x-trace-id`, `x-correlation-id`, `x-causation-id`; the context is rebuilt from headers at every hop. |
| 🧭 **Declared contexts** | Your own `AsyncLocalStorage` (environment, request id…) travels in headers and is restored behind every channel. *Since 0.18.* |
| 📡 **Outbound gRPC per message** | Pick the client per message, `nice-grpc` adapter, bulkhead per key, required deadlines. *Since 0.17.* |
| 🛡 **Idempotency** | `flow:*` / `activator:*` scopes with a swappable store (memory or Redis). |
| 🧾 **Sagas** | Units of work, compensation, locks, retry, `afterCommit` and state machines with `transition()`. |
| 🔒 **Privacy** | Marks private data so logs, stores and ledgers never keep it. |
| 🗺 **Live topology** | `GET /integration/graph` (JSON) and `/integration/graph/mermaid`. |
| 🪶 **No runtime dependencies for messaging** | Adapters are optional peers that you install only if you use them. |

```mermaid
flowchart LR
  IN["@InboundRest / gRPC / GraphQL / Rabbit"] --> C["Channels<br/>direct · queue · pubsub · fanout"]
  C --> F["Flow engine<br/>filter · transform · fanout · jump · reply"]
  F --> A["@ServiceActivator<br/>your class"]
  A --> OUT["Outbound<br/>REST · gRPC · Rabbit"]
  F -. "trace + idempotency" .-> C
```

## 🚀 Install

ESTELA is distributed as a **GitHub Release asset**, so you don't need an npm registry or a registry token. Pin an exact version:

```bash
npm install https://github.com/dyddtechnologies/estela-rt/releases/download/v0.18.0/estela-nest-0.18.0.tgz
```

<details>
<summary><b>Always install the newest release</b></summary>

```bash
V=$(curl -fsSL https://api.github.com/repos/dyddtechnologies/estela-rt/releases/latest | sed -n 's/.*"tag_name": *"v\([^"]*\)".*/\1/p')
npm install "https://github.com/dyddtechnologies/estela-rt/releases/download/v${V}/estela-nest-${V}.tgz"
```

Works the same with `pnpm add` and `yarn add`. The URL stays in your `package.json`, so builds are reproducible.
</details>

> **License key required.** ESTELA is proprietary software of D&DD Technologies. Its use is subject to a commercial license and requires a license key. See [License](#-license).

### 📋 Requirements

| Package | Version | |
|---|---|---|
| Node.js | **18+** | |
| `@nestjs/common`, `@nestjs/core` | 10 · 11 (see note) | peer |
| `@nestjs/swagger` | 7 · 8 · 11 | **optional** since 0.16, only for `setupIntegrationSwagger` |
| `reflect-metadata` | ≥ 0.1.13 | peer |
| `rxjs` | 7 | peer |
| `amqplib` · `@grpc/grpc-js` · `@nestjs/graphql` | — | **optional**, only for the RabbitMQ / gRPC / GraphQL adapters |

> **Compatibility notes (since v0.16.0)** (checked by compiling and booting the examples of this README in a clean NestJS 11 project, without `@nestjs/swagger`):
> - ✅ **NestJS 10 and 11** install without `--legacy-peer-deps`.
> - ✅ **`@nestjs/swagger` is optional.** Without it the graph routes and inbound DTOs simply carry no Swagger metadata; `setupIntegrationSwagger` throws `OptionalPeerMissingError` telling you to install it.
> - ✅ **`@estela/nest/testing`** resolves with every `moduleResolution`, Nest's default `"node"` included.
>
> On 0.15.x and older: NestJS 11 needs `npm install --legacy-peer-deps`, and `/testing` needs `"moduleResolution": "node16"`, `"nodenext"` or `"bundler"`.

### 📦 Entry points

| Import | What |
|---|---|
| `@estela/nest` | The runtime: `IntegrationModule`, `IntegrationFlow`, decorators, sagas… |
| `@estela/nest/testing` | Test helpers: `bindFlow`, `waitFor`, `createTestMessage`, `captureTrail`, `expectNoLeak`… |

It ships ESM, CommonJS and type declarations.

## ⚡ Quick start (5 minutes)

**1 · Declare channels and register your flows**

```ts
import { Module } from '@nestjs/common';
import { IntegrationModule } from '@estela/nest';

@Module({
  imports: [
    IntegrationModule.forRoot(
      {
        channels: [
          { name: 'orders.place', type: 'direct' },
          { name: 'orders.audit', type: 'queue', capacity: 10_000 },
          { name: 'domain.events', type: 'pubsub' },
        ],
        idempotency: { enabled: true },
      },
      [PlaceOrderFlow],
    ),
  ],
  providers: [InventoryActivator],
  controllers: [OrdersController],
})
export class AppModule {}
```

**2 · Describe the flow. It only knows channel names.**

```ts
import { FlowDefinition, IntegrationFlow } from '@estela/nest';

export const PlaceOrderFlow: FlowDefinition = {
  name: 'place-order',
  build: () =>
    IntegrationFlow.from('orders.place')
      .filter((p) => (p as { qty: number }).qty > 0)
      .wireTap('orders.audit')                                      // fire-and-forget copy
      .jumpTo([{ channel: 'inventory.reserve', timeoutMs: 3_000 }]) // await a reply
      .publish('domain.events', 'order.placed')
      .reply(),                                                     // answers the HTTP caller
};
```

**3 · Plug your class into a channel**

```ts
import { Injectable } from '@nestjs/common';
import { ServiceActivator } from '@estela/nest';

@Injectable()
export class InventoryActivator {
  @ServiceActivator('inventory.reserve')
  reserve(payload: unknown): string {
    return 'reserved'; // the return value answers the hop's reply channel
  }
}
```

**4 · Expose it**

```ts
import { Body, Controller, Post } from '@nestjs/common';
import { InboundRest } from '@estela/nest';

@Controller('orders')
export class OrdersController {
  @Post()
  @InboundRest({ channel: 'orders.place', requestReply: true, timeoutMs: 5_000 })
  place(@Body() dto: PlaceOrderDto): void {} // → { status: 'ok', result, headers }
}
```

**5 · Look at it**

```bash
curl localhost:3000/integration/graph/mermaid
```

### ⚙️ Options from your providers: `forRootAsync` (since 0.16)

When channels, care or outbound bindings come from configuration, build the options in a factory.
`flows` and `graph` stay static: Nest decides the controllers of a module before any provider exists.

```ts
import { Injectable, Module } from '@nestjs/common';
import { IntegrationModule } from '@estela/nest';

@Injectable()
export class AppConfig {
  readonly auditCapacity = Number(process.env.AUDIT_CAPACITY ?? 10_000);
}

@Module({ providers: [AppConfig], exports: [AppConfig] })
export class ConfigModule {}

@Module({
  imports: [
    IntegrationModule.forRootAsync({
      imports: [ConfigModule],
      inject: [AppConfig],
      useFactory: (config: AppConfig) => ({
        channels: [
          { name: 'orders.place', type: 'direct' },
          { name: 'orders.audit', type: 'queue', capacity: config.auditCapacity },
        ],
        idempotency: { enabled: true },
      }),
      flows: [PlaceOrderFlow], // static, like forRoot's second argument
      graph: false,            // static too: never returned by useFactory
    }),
  ],
})
export class AppModule {}
```

Same boot log and same graph as `forRoot` with the same options. A factory that throws or rejects, or
that returns `graph`, fails the boot with `IntegrationConfigError` (`forRootAsync: …`, the original
error in `cause`). The factory may return a promise.

## 📨 Channels

| Kind | Semantics |
|---|---|
| `direct` | One subscriber; `send` awaits the handler. With no subscriber it **throws**. |
| `queue` | FIFO buffer with round-robin and a capacity. Overflow is an **error, never a silent drop**. |
| `pubsub` | Broadcast with `*` / `#` routing keys, round-robin groups and per-subscriber fault isolation. |
| `fanout` | Copies to bindings and subscribers, awaited or fire-and-forget, with an A↔B **cycle guard**. |

## 🧩 Flow DSL

| Step | Semantics |
|---|---|
| `filter` | Ends the flow successfully when the predicate fails. `whenDropped.reply` answers the caller right away. |
| `transform` / `handle` | Replace the payload; `handle` never triggers a reply. |
| `headers(values \| fn)` | Merges headers (tenant, sender…) into the message. |
| `wireTap` | Fire-and-forget copy that never answers the caller and swallows errors. |
| `fanoutTo` | Parallel group; `wait: false` sends failures to `error.channel`. |
| `jumpTo` / `jump` | Awaits a reply with a timeout and collects it in `jumpReplies[channel]`. |
| `publish` | Publishes with a routing key; the pipeline keeps going. |
| `route` / `to` | Sends to a dynamic channel, or to a fixed one, and **ends** the flow. |
| `reply` | Answers the inbound caller with `'current'` or `'jumpMerge'`. |

## 📡 Outbound gRPC per message

> *Since 0.17.*

`OutboundGrpcGateway` makes request/reply gRPC calls with deadlines, tries, typed errors and trace
metadata. You keep your gRPC client: Estela takes a call function and never imports one.

```ts
import { Injectable, OnModuleInit } from '@nestjs/common';
import { niceGrpcUnary, OutboundGrpcGateway } from '@estela/nest';
import { Metadata } from 'nice-grpc-common';

// Any nice-grpc client (or a stub with the same shape): (request, { signal, deadline, metadata })
interface ProjectsClient {
  getProject(request: GetProjectRequest, options?: { signal?: AbortSignal; deadline?: Date; metadata?: Metadata }): Promise<Project>;
}
declare const clients: Record<string, ProjectsClient>; // one client per region

@Injectable()
export class ProjectsOut implements OnModuleInit {
  constructor(private readonly grpcOut: OutboundGrpcGateway) {}

  onModuleInit(): void {
    this.grpcOut.bind<GetProjectRequest, Project>({
      name: 'projects.get',
      method: 'Projects/GetProject',
      // Called once per message, before the first try: pick the client of this message.
      resolveCall: (ctx) => {
        const client = clients[String(ctx.message.headers['x-region'])];
        if (!client) throw new Error('unknown region'); // -> OutboundGrpcError kind 'resolve', no try runs
        return niceGrpcUnary(client.getProject.bind(client), (entries) => Metadata(entries));
      },
      care: {
        patience: { eachTryMs: 2_000 },
        tries: { max: 3 },
        // A bulkhead per region: 4 calls in flight for each value, at most 50 regions kept (LRU).
        lanes: { count: 4, key: (ctx) => String(ctx.message?.headers['x-region']), maxKeys: 50 },
      },
    }); // bound after boot: still logged once and shown in /integration/graph
  }

  get(id: string, region: string): Promise<Project> {
    return this.grpcOut.request<Project>('projects.get', {
      payload: { id },
      headers: { idempotencyKey: `project:${id}`, 'x-region': region },
    });
  }
}
```

| Option | What it does |
|---|---|
| `call(request, init, ctx)` | One unary RPC. `init` = `{ metadata, deadline, timeoutMs, signal }`; `ctx` = `{ name, method, channel, message, attempts }`. Two-parameter functions still compile. |
| `resolveCall(ctx)` | Picks the call function of one message (its region, tenant, environment). Declare exactly one of `call` and `resolveCall`. |
| `niceGrpcUnary(method, toMetadata)` | Adapts a [nice-grpc](https://github.com/deeplay-io/nice-grpc) unary method: passes the try's `signal` always and `deadline` when the try has one. `grpcUnary` does the same for `@grpc/grpc-js` callback clients. |
| `lanes: { count, key, maxKeys }` | One group of `count` lanes (plus `waitlist`) **per key value**, so one slow region cannot take the lanes of the others. `maxKeys` (default 1000) bounds the groups, least recently used first. Not on inbound. |
| `outbound: { grpc: { requireDeadline: true } }` | Refuses at boot every gRPC binding whose `patience.eachTryMs` resolves to 0 (`CareConfigError`: `no deadline`), and shows `patience <time>` in every boot line. Default `false`. |

**Cancellation (behaviour change).** A gRPC call made inside a care scope (an activator or a flow
`handle` step with its own `patience`) now receives that scope's abort signal, even when the binding
has `eachTryMs: 0`. When the scope is cancelled from outside, the try fails at once with
`OutboundGrpcError` `kind: 'cancelled'`, code 1 (`CANCELLED`), classified `rejected`: no more tries
and not counted by the valve, even if your call function ignores the signal. A try that runs out of
its own time is still `kind: 'deadline'`, code 4.

## 🧭 Declared contexts

> *Since 0.18.*

An app that keeps request data in its own `AsyncLocalStorage` (environment, request id, caller)
declares each one as a `ContextSpec`. Estela **captures** it into message headers at every entry and
**restores** it at every dispatch, so a handler behind a `queue`, `pubsub` or `fanout` still sees it.

```ts
import { AsyncLocalStorage } from 'node:async_hooks';
import { IntegrationModule, type ContextSpec, type ContextValues } from '@estela/nest';

const envStore = new AsyncLocalStorage<ContextValues>();
const requestStore = new AsyncLocalStorage<ContextValues>();

const contexts: ContextSpec[] = [
  {
    name: 'env',
    headers: ['x-env'],
    required: true,                 // a dispatch without x-env fails with ContextMissingError
    wire: { 'x-env': 'x-env' },     // the only context header sent to gRPC metadata / HTTP headers
    capture: () => envStore.getStore(),
    restore: (values, fn) => envStore.run({ ...values }, fn),
  },
  {
    name: 'request',
    headers: ['x-request-id'],
    correlationId: (values) => values['x-request-id'], // new messages (and outbound x-correlation-id) use it
    capture: () => requestStore.getStore(),
    restore: (values, fn) => requestStore.run({ ...values }, fn),
  },
];

IntegrationModule.forRoot({
  context: contexts,
  channels: [
    { name: 'orders.place', type: 'direct' },                     // direct: 'all' by default
    { name: 'orders.work', type: 'queue', context: 'all' },
    { name: 'orders.audit', type: 'pubsub', context: ['request'] },
    { name: 'metrics', type: 'queue', context: 'none' },          // never restored
  ],
});
```

| Rule | |
|---|---|
| **Per channel** | With `forRoot({ context })`, every `queue`, `pubsub` and `fanout` channel declares `context`: `'all'`, a list of names or `'none'`. A `direct` channel without it applies `'all'`. Otherwise boot fails with `ContextConfigError`. |
| **Capture** | Every entry (`registry.send`, inbound REST · gRPC · GraphQL · Rabbit, reply gateway, outbound `request`, `SagaRunner.run`) calls `capture()`. A header the message already carries is kept. A `capture()` that throws or returns a bad value fails the entry with `ContextCaptureError`. |
| **Restore** | Activators, flow steps, outbound bindings (`request`, `call`, `resolveCall`, care keys) and saga steps run inside `restore(values, fn)`. A `restore` that throws fails the dispatch with `ContextRestoreError` before the handler runs. |
| **`required`** | A dispatch that applies the context and misses one of its headers fails with `ContextMissingError` (context, header and channel, never a value). |
| **`'none'`** | No `restore` on that channel; the headers stay on the message for the next hop. |
| **Headers** | Context headers are reserved: a flow `headers(...)` step and the targets of `carryHeaders` refuse them. They never reach the wire, except those you map in `wire`. `sensitive: true` (or a list) hides them in logs and records, even with `privacy: false`. Each value is capped at 1024 UTF-16 code units (`contextLimits.maxValueLength`). |
| **Correlation** | At most one context declares `correlationId(values)`. New messages then take that value as `correlationId`, and outbound gRPC calls send it as `x-correlation-id`. Without it nothing changes. |

Boot logs one line per context, never a value: `context: env headers [x-env] (required)`.

## 🔭 Observability

```bash
curl localhost:3000/integration/graph          # nodes · edges · flows (JSON)
curl localhost:3000/integration/graph/mermaid  # topology as Mermaid
```

- **Boot log:** lists every activator, inbound and outbound. Since 0.16 that includes outbound bindings you bind later (for example in `onModuleInit`): each one is logged once, when bound, and a REST or gRPC binding with a channel joins `/integration/graph`.
- **Headers carried on every hop:**
  - `x-trace-id` / `x-span-id` / `x-parent-span-id`;
  - `x-correlation-id` / `x-causation-id`;
  - `idempotency-key`.

## 🧪 Testing

```ts
import { bindFlow, waitFor, MemoryIdempotencyStore, captureTrail, expectNoLeak } from '@estela/nest/testing';

bindFlow(PlaceOrderFlow, registry);
await registry.send('orders.place', { qty: 2, sku: 'A' });
const reply = await waitFor(registry, 'reply.http-1', 2_000);
```

`captureTrail()` + `expectNoLeak()` prove that a secret (a card number, a token) never reaches a log, a store or a ledger.

*Since 0.18:* `testContext(name, headers, options)` gives you a `ContextSpec` over its own store, plus `run`, `current` and `disable`:

```ts
import { testContext } from '@estela/nest/testing';

const env = testContext('env', ['x-env'], { required: true });
// IntegrationModule.forRoot({ context: [env], channels: [...] })

it('keeps the environment behind a queue', async () => {
  await env.run({ 'x-env': 'staging' }, () => registry.send('orders.place', { qty: 1 }));
  // inside the handler: env.current() -> { 'x-env': 'staging' }
});
afterAll(() => env.disable());
```

## 🤖 Skills for AI agents

[`skills/`](./skills) holds portable `SKILL.md` skills so coding agents (Claude Code, Codex, Cursor, any
SKILL.md-compatible runtime) use ESTELA the right way instead of rewriting what it already does:

| Skill | Use it to |
|---|---|
| [`estela-setup`](./skills/estela-setup/SKILL.md) | Add ESTELA to a NestJS service: module, care, privacy, sagas |
| [`estela-flows`](./skills/estela-flows/SKILL.md) | Write channels, flows and activators with the invariants |
| [`estela-testing`](./skills/estela-testing/SKILL.md) | Test flows deterministically, including leak checks and profiling |
| [`estela-review`](./skills/estela-review/SKILL.md) | Review a pull request that uses ESTELA |

```bash
for s in estela-setup estela-flows estela-testing estela-review; do cp -R skills/$s ~/.claude/skills/; done
```

## 🔄 Upgrading

1. **Install the new version's URL** (see [Releases](https://github.com/dyddtechnologies/estela-rt/releases); each one lists its changes).
2. **Read the notes** for anything marked **BREAKING** or **behaviour change**.
3. **Run your test suite.**
4. **Compare the boot log** and `/integration/graph` with the previous version: you should see the same activators, inbound and outbound endpoints.

| Version | What to check |
|---|---|
| **0.16** | `@nestjs/swagger` is now optional: if you call `setupIntegrationSwagger`, keep it in your own `package.json`. Bindings made after boot now show up in the boot log and the graph. |
| **0.17** | gRPC calls inside a care scope get its signal and fail as `cancelled` (no more tries) when it is cancelled, see [Cancellation](#-outbound-grpc-per-message). |
| **0.18** | Declared contexts are opt-in: without `forRoot({ context })` nothing changes. |

## ❓ FAQ

<details><summary><b>Do I need a message broker?</b></summary>

No. Channels are in memory. RabbitMQ, gRPC and GraphQL are optional adapters for talking to the outside world.
</details>

<details><summary><b>Why isn't it on npm?</b></summary>

GitHub Releases give you exact, immutable tarballs without a registry account or registry token. Install by URL and pin it. Being able to download the package does not grant a right to use it: see [License](#-license).
</details>

<details><summary><b>Can I use it in a commercial product?</b></summary>

Only under a commercial license from D&DD Technologies. ESTELA is proprietary software and requires a license key. See [License](#-license).
</details>

<details><summary><b>Where is the full reference?</b></summary>

The package ships its type declarations, so your editor documents every option of `forRoot`, the flow DSL, adapters, sagas, privacy and care policies. Each [release](https://github.com/dyddtechnologies/estela-rt/releases) lists what changed. For anything else, [open an issue](https://github.com/dyddtechnologies/estela-rt/issues).
</details>

## 💬 Support

Questions or bugs: [open an issue](https://github.com/dyddtechnologies/estela-rt/issues). Include:

- the ESTELA, Node and NestJS versions;
- a minimal reproduction.

## 📜 License

Copyright (c) D&DD Technologies. All rights reserved. **Use of ESTELA is subject to a commercial license and requires a license key.** See [`LICENSE`](./LICENSE). To get a license and a key, contact [D&DD Tech](https://www.dyddtech.com).

This repository distributes the packaged runtime and how to use it.

---

<div align="center">
  <sub><b>ESTELA</b> — built with ☄️ by <a href="https://www.dyddtech.com"><b>D&DD Tech</b></a> · Copyright © 2026 D&DD Inversiones</sub>
</div>
