<div align="center">
  <img src="assets/estela-banner.svg" alt="ESTELA — runtime de Enterprise Integration Patterns para NestJS" width="100%" />

  **Enterprise Integration Patterns para NestJS, con la semántica de Spring Integration y nativo de Node.**<br/>
  *El flujo le habla a canales, no a clases.*

  [![release](https://img.shields.io/github/v/release/dyddtechnologies/estela-rt?label=release&color=7c3aed)](https://github.com/dyddtechnologies/estela-rt/releases/latest)
  [![descargas](https://img.shields.io/github/downloads/dyddtechnologies/estela-rt/total?label=descargas&color=0ea5e9)](https://github.com/dyddtechnologies/estela-rt/releases)
  [![Node](https://img.shields.io/badge/node-%E2%89%A518-339933?logo=node.js&logoColor=white)](#-requisitos)
  [![NestJS](https://img.shields.io/badge/NestJS-10%20%7C%2011-E0234E?logo=nestjs&logoColor=white)](#-requisitos)
  [![TypeScript](https://img.shields.io/badge/TypeScript-listo-3178C6?logo=typescript&logoColor=white)](#-puntos-de-entrada)
  [![licencia](https://img.shields.io/badge/licencia-comercial-blue)](#-licencia)
  [![D&DD Tech](https://img.shields.io/badge/por-D%26DD%20Tech-0A66C2)](https://www.dyddtech.com)

  [English](./README.md) · **Español**

  [Instalar](#-instalar) · [Inicio rápido](#-inicio-rápido-5-minutos) · [Qué trae](#-qué-trae) · [Canales](#-canales) · [DSL de flujos](#-dsl-de-flujos) · [gRPC](#-grpc-saliente-por-mensaje) · [Contextos](#-contextos-declarados) · [Observabilidad](#-observabilidad) · [Pruebas](#-pruebas) · [Actualizar](#-actualizar) · [Preguntas](#-preguntas-frecuentes)
</div>

---

> **Estela**: la que deja un cometa al pasar. Cada mensaje que pasa por el runtime deja un rastro: un `traceId`,
> un `spanId` y un `history` de saltos. Cada salto es un punto de esa estela.

## ✨ Qué trae

| | |
|---|---|
| 📨 **4 tipos de canal con semántica EIP real** | `direct` · `queue` · `pubsub` · `fanout`, en memoria. Los brokers se conectan como puertos. |
| 🧩 **DSL de flujos fluido** | `filter → transform → wireTap → fanoutTo → jumpTo → publish → route → to → reply` |
| 🔁 **Request/reply** | Canales de respuesta efímeros y timeouts sin carreras. |
| 🛰 **Adaptadores de entrada** | REST · gRPC · RabbitMQ · GraphQL, **declarados en tus controllers**. |
| 🔭 **Trazas** | `x-trace-id`, `x-correlation-id`, `x-causation-id`; el contexto se reconstruye de los headers en cada salto. |
| 🧭 **Contextos declarados** | Tu propio `AsyncLocalStorage` (entorno, id de petición…) viaja en headers y se restaura detrás de cada canal. *Desde 0.18.* |
| 📡 **gRPC saliente por mensaje** | Elige el cliente por mensaje, adaptador de `nice-grpc`, bulkhead por clave, deadlines obligatorios. *Desde 0.17.* |
| 🛡 **Idempotencia** | Scopes `flow:*` / `activator:*` con store intercambiable (memoria o Redis). |
| 🧾 **Sagas** | Unidades de trabajo, compensación, locks, reintentos, `afterCommit` y máquinas de estado con `transition()`. |
| 🔒 **Privacidad** | Marca los datos privados para que logs, stores y ledgers nunca los guarden. |
| 🗺 **Topología en vivo** | `GET /integration/graph` (JSON) y `/integration/graph/mermaid`. |
| 🪶 **Sin dependencias de runtime para la mensajería** | Los adaptadores son peers opcionales que instalas solo si los usas. |

```mermaid
flowchart LR
  IN["@InboundRest / gRPC / GraphQL / Rabbit"] --> C["Canales<br/>direct · queue · pubsub · fanout"]
  C --> F["Motor de flujos<br/>filter · transform · fanout · jump · reply"]
  F --> A["@ServiceActivator<br/>tu clase"]
  A --> OUT["Salida<br/>REST · gRPC · Rabbit"]
  F -. "traza + idempotencia" .-> C
```

## 🚀 Instalar

ESTELA se distribuye como **asset de una GitHub Release**, así que no necesitas un registro npm ni un token de registro. Fija una versión exacta:

```bash
npm install https://github.com/dyddtechnologies/estela-rt/releases/download/v0.18.0/estela-nest-0.18.0.tgz
```

<details>
<summary><b>Instalar siempre la versión más nueva</b></summary>

```bash
V=$(curl -fsSL https://api.github.com/repos/dyddtechnologies/estela-rt/releases/latest | sed -n 's/.*"tag_name": *"v\([^"]*\)".*/\1/p')
npm install "https://github.com/dyddtechnologies/estela-rt/releases/download/v${V}/estela-nest-${V}.tgz"
```

Funciona igual con `pnpm add` y `yarn add`. La URL queda en tu `package.json`, así que los builds son reproducibles.
</details>

> **Hace falta una llave de licencia.** ESTELA es software propietario de D&DD Technologies. Su uso está sujeto a licencia comercial y necesita una llave de licencia. Consulta [Licencia](#-licencia).

### 📋 Requisitos

| Paquete | Versión | |
|---|---|---|
| Node.js | **18+** | |
| `@nestjs/common`, `@nestjs/core` | 10 · 11 (ver nota) | peer |
| `@nestjs/swagger` | 7 · 8 · 11 | **opcional** desde 0.16, solo para `setupIntegrationSwagger` |
| `reflect-metadata` | ≥ 0.1.13 | peer |
| `rxjs` | 7 | peer |
| `amqplib` · `@grpc/grpc-js` · `@nestjs/graphql` | — | **opcionales**, solo para los adaptadores RabbitMQ / gRPC / GraphQL |

> **Notas de compatibilidad (desde v0.16.0)** (verificadas compilando y arrancando los ejemplos de este README en un proyecto NestJS 11 limpio, sin `@nestjs/swagger`):
> - ✅ **NestJS 10 y 11** instalan sin `--legacy-peer-deps`.
> - ✅ **`@nestjs/swagger` es opcional.** Sin él, las rutas del grafo y los DTO de entrada simplemente no llevan metadatos de Swagger; `setupIntegrationSwagger` lanza `OptionalPeerMissingError` y te dice que lo instales.
> - ✅ **`@estela/nest/testing`** se resuelve con cualquier `moduleResolution`, incluido el `"node"` por defecto de Nest.
>
> En 0.15.x y anteriores: NestJS 11 necesita `npm install --legacy-peer-deps`, y `/testing` necesita `"moduleResolution": "node16"`, `"nodenext"` o `"bundler"`.

### 📦 Puntos de entrada

| Import | Qué |
|---|---|
| `@estela/nest` | El runtime: `IntegrationModule`, `IntegrationFlow`, decoradores, sagas… |
| `@estela/nest/testing` | Ayudas para pruebas: `bindFlow`, `waitFor`, `createTestMessage`, `captureTrail`, `expectNoLeak`… |

Trae ESM, CommonJS y declaraciones de tipos.

## ⚡ Inicio rápido (5 minutos)

**1 · Declara los canales y registra tus flujos**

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

**2 · Describe el flujo. Solo conoce nombres de canales.**

```ts
import { FlowDefinition, IntegrationFlow } from '@estela/nest';

export const PlaceOrderFlow: FlowDefinition = {
  name: 'place-order',
  build: () =>
    IntegrationFlow.from('orders.place')
      .filter((p) => (p as { qty: number }).qty > 0)
      .wireTap('orders.audit')                                      // copia sin esperar
      .jumpTo([{ channel: 'inventory.reserve', timeoutMs: 3_000 }]) // espera una respuesta
      .publish('domain.events', 'order.placed')
      .reply(),                                                     // responde al cliente HTTP
};
```

**3 · Conecta tu clase a un canal**

```ts
import { Injectable } from '@nestjs/common';
import { ServiceActivator } from '@estela/nest';

@Injectable()
export class InventoryActivator {
  @ServiceActivator('inventory.reserve')
  reserve(payload: unknown): string {
    return 'reserved'; // lo que retorna responde al canal de respuesta del salto
  }
}
```

**4 · Expónlo**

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

**5 · Míralo**

```bash
curl localhost:3000/integration/graph/mermaid
```

### ⚙️ Opciones desde tus providers: `forRootAsync` (desde 0.16)

Cuando los canales, el care o las bindings salientes salen de la configuración, arma las opciones en una
fábrica. `flows` y `graph` siguen siendo estáticos: Nest decide los controllers de un módulo antes de que
exista cualquier provider.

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
      flows: [PlaceOrderFlow], // estático, como el segundo argumento de forRoot
      graph: false,            // también estático: useFactory nunca lo devuelve
    }),
  ],
})
export class AppModule {}
```

Mismo log de arranque y mismo grafo que `forRoot` con las mismas opciones. Una fábrica que lanza o
rechaza, o que devuelve `graph`, hace fallar el arranque con `IntegrationConfigError` (`forRootAsync: …`,
con el error original en `cause`). La fábrica puede devolver una promesa.

## 📨 Canales

| Tipo | Semántica |
|---|---|
| `direct` | Un suscriptor; `send` espera al handler. Sin suscriptor **lanza error**. |
| `queue` | Buffer FIFO con round-robin y capacidad. El desborde es un **error, nunca una pérdida silenciosa**. |
| `pubsub` | Broadcast con routing keys `*` / `#`, grupos round-robin y aislamiento de fallas por suscriptor. |
| `fanout` | Copia a bindings y suscriptores, esperando o no, con **guarda de ciclos** A↔B. |

## 🧩 DSL de flujos

| Paso | Semántica |
|---|---|
| `filter` | Termina el flujo con éxito cuando el predicado falla. `whenDropped.reply` responde al cliente al instante. |
| `transform` / `handle` | Reemplazan el payload; `handle` nunca dispara una respuesta. |
| `headers(values \| fn)` | Mezcla headers (tenant, remitente…) en el mensaje. |
| `wireTap` | Copia sin esperar que nunca responde al cliente y se traga los errores. |
| `fanoutTo` | Grupo en paralelo; con `wait: false` las fallas van a `error.channel`. |
| `jumpTo` / `jump` | Espera una respuesta con timeout y la guarda en `jumpReplies[channel]`. |
| `publish` | Publica con routing key; el pipeline sigue. |
| `route` / `to` | Envía a un canal dinámico, o a uno fijo, y **termina** el flujo. |
| `reply` | Responde al cliente de entrada con `'current'` o `'jumpMerge'`. |

## 📡 gRPC saliente por mensaje

> *Desde 0.17.*

`OutboundGrpcGateway` hace llamadas gRPC de petición/respuesta con deadlines, reintentos, errores tipados y
metadatos de traza. Tú conservas tu cliente gRPC: Estela recibe una función de llamada y nunca importa uno.

```ts
import { Injectable, OnModuleInit } from '@nestjs/common';
import { niceGrpcUnary, OutboundGrpcGateway } from '@estela/nest';
import { Metadata } from 'nice-grpc-common';

// Cualquier cliente de nice-grpc (o un stub con la misma forma): (request, { signal, deadline, metadata })
interface ProjectsClient {
  getProject(request: GetProjectRequest, options?: { signal?: AbortSignal; deadline?: Date; metadata?: Metadata }): Promise<Project>;
}
declare const clients: Record<string, ProjectsClient>; // un cliente por región

@Injectable()
export class ProjectsOut implements OnModuleInit {
  constructor(private readonly grpcOut: OutboundGrpcGateway) {}

  onModuleInit(): void {
    this.grpcOut.bind<GetProjectRequest, Project>({
      name: 'projects.get',
      method: 'Projects/GetProject',
      // Se llama una vez por mensaje, antes del primer intento: elige el cliente de ese mensaje.
      resolveCall: (ctx) => {
        const client = clients[String(ctx.message.headers['x-region'])];
        if (!client) throw new Error('unknown region'); // -> OutboundGrpcError kind 'resolve', no corre ningún intento
        return niceGrpcUnary(client.getProject.bind(client), (entries) => Metadata(entries));
      },
      care: {
        patience: { eachTryMs: 2_000 },
        tries: { max: 3 },
        // Un bulkhead por región: 4 llamadas en vuelo por cada valor, como mucho 50 regiones (LRU).
        lanes: { count: 4, key: (ctx) => String(ctx.message?.headers['x-region']), maxKeys: 50 },
      },
    }); // ligada después del arranque: igual se loguea una vez y aparece en /integration/graph
  }

  get(id: string, region: string): Promise<Project> {
    return this.grpcOut.request<Project>('projects.get', {
      payload: { id },
      headers: { idempotencyKey: `project:${id}`, 'x-region': region },
    });
  }
}
```

| Opción | Qué hace |
|---|---|
| `call(request, init, ctx)` | Una RPC unaria. `init` = `{ metadata, deadline, timeoutMs, signal }`; `ctx` = `{ name, method, channel, message, attempts }`. Las funciones de dos parámetros siguen compilando. |
| `resolveCall(ctx)` | Elige la función de llamada de un mensaje (su región, tenant o entorno). Declara exactamente una de `call` y `resolveCall`. |
| `niceGrpcUnary(method, toMetadata)` | Adapta un método unario de [nice-grpc](https://github.com/deeplay-io/nice-grpc): pasa siempre la `signal` del intento y el `deadline` cuando el intento tiene uno. `grpcUnary` hace lo mismo para clientes de `@grpc/grpc-js` con callback. |
| `lanes: { count, key, maxKeys }` | Un grupo de `count` lanes (más `waitlist`) **por cada valor de la clave**, para que una región lenta no se quede con las lanes de las demás. `maxKeys` (por defecto 1000) acota los grupos, descartando primero el menos usado. No aplica a la entrada. |
| `outbound: { grpc: { requireDeadline: true } }` | Rechaza en el arranque toda binding gRPC cuyo `patience.eachTryMs` resuelva a 0 (`CareConfigError`: `no deadline`) y muestra `patience <tiempo>` en cada línea de arranque. Por defecto `false`. |

**Cancelación (cambio de comportamiento).** Una llamada gRPC hecha dentro de un ámbito de care (un activator
o un paso `handle` de un flujo con su propio `patience`) ahora recibe la señal de abort de ese ámbito, aunque
la binding tenga `eachTryMs: 0`. Cuando el ámbito se cancela desde fuera, el intento falla de inmediato con
`OutboundGrpcError` `kind: 'cancelled'`, código 1 (`CANCELLED`), clasificado `rejected`: sin más intentos y
sin contar en el valve, aunque tu función de llamada ignore la señal. Un intento que se queda sin su propio
tiempo sigue siendo `kind: 'deadline'`, código 4.

## 🧭 Contextos declarados

> *Desde 0.18.*

Una app que guarda datos de la petición en su propio `AsyncLocalStorage` (entorno, id de petición, quién
llama) declara cada uno como un `ContextSpec`. Estela lo **captura** en headers del mensaje en cada entrada y
lo **restaura** en cada despacho, así que un handler detrás de un `queue`, `pubsub` o `fanout` lo sigue viendo.

```ts
import { AsyncLocalStorage } from 'node:async_hooks';
import { IntegrationModule, type ContextSpec, type ContextValues } from '@estela/nest';

const envStore = new AsyncLocalStorage<ContextValues>();
const requestStore = new AsyncLocalStorage<ContextValues>();

const contexts: ContextSpec[] = [
  {
    name: 'env',
    headers: ['x-env'],
    required: true,                 // un despacho sin x-env falla con ContextMissingError
    wire: { 'x-env': 'x-env' },     // el único header de contexto que sale en metadatos gRPC / headers HTTP
    capture: () => envStore.getStore(),
    restore: (values, fn) => envStore.run({ ...values }, fn),
  },
  {
    name: 'request',
    headers: ['x-request-id'],
    correlationId: (values) => values['x-request-id'], // lo usan los mensajes nuevos (y el x-correlation-id saliente)
    capture: () => requestStore.getStore(),
    restore: (values, fn) => requestStore.run({ ...values }, fn),
  },
];

IntegrationModule.forRoot({
  context: contexts,
  channels: [
    { name: 'orders.place', type: 'direct' },                     // direct: 'all' por defecto
    { name: 'orders.work', type: 'queue', context: 'all' },
    { name: 'orders.audit', type: 'pubsub', context: ['request'] },
    { name: 'metrics', type: 'queue', context: 'none' },          // nunca se restaura
  ],
});
```

| Regla | |
|---|---|
| **Por canal** | Con `forRoot({ context })`, todo canal `queue`, `pubsub` y `fanout` declara `context`: `'all'`, una lista de nombres o `'none'`. Un `direct` sin él aplica `'all'`. Si no, el arranque falla con `ContextConfigError`. |
| **Captura** | Cada entrada (`registry.send`, entradas REST · gRPC · GraphQL · Rabbit, reply gateway, `request` saliente, `SagaRunner.run`) llama a `capture()`. Un header que el mensaje ya trae se conserva. Un `capture()` que lanza o devuelve un valor inválido hace fallar la entrada con `ContextCaptureError`. |
| **Restauración** | Activators, pasos de flujo, bindings salientes (`request`, `call`, `resolveCall`, claves de care) y pasos de saga corren dentro de `restore(values, fn)`. Un `restore` que lanza hace fallar el despacho con `ContextRestoreError` antes de llamar al handler. |
| **`required`** | Un despacho que aplica el contexto y no trae alguno de sus headers falla con `ContextMissingError` (contexto, header y canal, nunca un valor). |
| **`'none'`** | Ese canal no llama a `restore`; los headers se quedan en el mensaje para el siguiente salto. |
| **Headers** | Los headers de contexto son reservados: un paso `headers(...)` de un flujo y los destinos de `carryHeaders` los rechazan. Nunca salen al cable, salvo los que mapees en `wire`. `sensitive: true` (o una lista) los oculta en logs y registros, también con `privacy: false`. Cada valor se limita a 1024 unidades de código UTF-16 (`contextLimits.maxValueLength`). |
| **Correlación** | Como mucho un contexto declara `correlationId(values)`. Entonces los mensajes nuevos toman ese valor como `correlationId`, y las llamadas gRPC salientes lo envían como `x-correlation-id`. Sin él no cambia nada. |

El arranque loguea una línea por contexto, nunca un valor: `context: env headers [x-env] (required)`.

## 🔭 Observabilidad

```bash
curl localhost:3000/integration/graph          # nodos · aristas · flujos (JSON)
curl localhost:3000/integration/graph/mermaid  # topología en Mermaid
```

- **Log de arranque:** lista cada activator, entrada y salida. Desde 0.16 incluye las bindings salientes que ligas después (por ejemplo en `onModuleInit`): cada una se loguea una vez, al ligarla, y una binding REST o gRPC con canal entra en `/integration/graph`.
- **Headers que viajan en cada salto:**
  - `x-trace-id` / `x-span-id` / `x-parent-span-id`;
  - `x-correlation-id` / `x-causation-id`;
  - `idempotency-key`.

## 🧪 Pruebas

```ts
import { bindFlow, waitFor, MemoryIdempotencyStore, captureTrail, expectNoLeak } from '@estela/nest/testing';

bindFlow(PlaceOrderFlow, registry);
await registry.send('orders.place', { qty: 2, sku: 'A' });
const reply = await waitFor(registry, 'reply.http-1', 2_000);
```

`captureTrail()` + `expectNoLeak()` prueban que un secreto (una tarjeta, un token) nunca llega a un log, un store o un ledger.

*Desde 0.18:* `testContext(name, headers, options)` te da un `ContextSpec` sobre su propio store, más `run`, `current` y `disable`:

```ts
import { testContext } from '@estela/nest/testing';

const env = testContext('env', ['x-env'], { required: true });
// IntegrationModule.forRoot({ context: [env], channels: [...] })

it('keeps the environment behind a queue', async () => {
  await env.run({ 'x-env': 'staging' }, () => registry.send('orders.place', { qty: 1 }));
  // dentro del handler: env.current() -> { 'x-env': 'staging' }
});
afterAll(() => env.disable());
```

## 🤖 Skills para agentes de IA

[`skills/`](./skills) trae skills `SKILL.md` portables para que los agentes de código (Claude Code, Codex,
Cursor o cualquier runtime compatible con SKILL.md) usen ESTELA como corresponde en vez de reescribir lo
que ya hace:

| Skill | Para qué |
|---|---|
| [`estela-setup`](./skills/estela-setup/SKILL.md) | Agregar ESTELA a un servicio NestJS: módulo, care, privacidad, sagas |
| [`estela-flows`](./skills/estela-flows/SKILL.md) | Escribir canales, flujos y activators respetando las invariantes |
| [`estela-testing`](./skills/estela-testing/SKILL.md) | Probar flujos de forma determinista, con chequeo de fugas y perfilado |
| [`estela-review`](./skills/estela-review/SKILL.md) | Revisar un pull request que usa ESTELA |

```bash
for s in estela-setup estela-flows estela-testing estela-review; do cp -R skills/$s ~/.claude/skills/; done
```

## 🔄 Actualizar

1. **Instala la URL de la versión nueva** (ver [Releases](https://github.com/dyddtechnologies/estela-rt/releases); cada una lista sus cambios).
2. **Lee las notas** buscando **BREAKING** o **behaviour change**.
3. **Corre tus pruebas.**
4. **Compara el log de arranque** y `/integration/graph` con la versión anterior: deben aparecer los mismos activators, entradas y salidas.

| Versión | Qué revisar |
|---|---|
| **0.16** | `@nestjs/swagger` ahora es opcional: si llamas a `setupIntegrationSwagger`, déjalo en tu propio `package.json`. Las bindings ligadas después del arranque ahora aparecen en el log de arranque y en el grafo. |
| **0.17** | Las llamadas gRPC dentro de un ámbito de care reciben su señal y fallan como `cancelled` (sin más intentos) cuando se cancela; ver [Cancelación](#-grpc-saliente-por-mensaje). |
| **0.18** | Los contextos declarados son opt-in: sin `forRoot({ context })` no cambia nada. |

## ❓ Preguntas frecuentes

<details><summary><b>¿Necesito un broker de mensajes?</b></summary>

No. Los canales viven en memoria. RabbitMQ, gRPC y GraphQL son adaptadores opcionales para hablar con el exterior.
</details>

<details><summary><b>¿Por qué no está en npm?</b></summary>

Las GitHub Releases dan tarballs exactos e inmutables sin cuenta ni token de registro. Instala por URL y fíjala. Poder descargar el paquete no da derecho a usarlo: consulta [Licencia](#-licencia).
</details>

<details><summary><b>¿Lo puedo usar en un producto comercial?</b></summary>

Solo con una licencia comercial de D&DD Technologies. ESTELA es software propietario y necesita una llave de licencia. Consulta [Licencia](#-licencia).
</details>

<details><summary><b>¿Dónde está la referencia completa?</b></summary>

El paquete trae sus declaraciones de tipos, así que tu editor documenta cada opción de `forRoot`, el DSL de flujos, los adaptadores, las sagas, la privacidad y las políticas de cuidado. Cada [release](https://github.com/dyddtechnologies/estela-rt/releases) lista lo que cambió. Para lo demás, [abre un issue](https://github.com/dyddtechnologies/estela-rt/issues).
</details>

## 💬 Soporte

Preguntas o errores: [abre un issue](https://github.com/dyddtechnologies/estela-rt/issues). Incluye:

- las versiones de ESTELA, Node y NestJS;
- una reproducción mínima.

## 📜 Licencia

Copyright (c) D&DD Technologies. Todos los derechos reservados. **El uso de ESTELA está sujeto a licencia comercial y necesita una llave de licencia.** Consulta [`LICENSE`](./LICENSE). Para obtener una licencia y una llave, contacta a [D&DD Tech](https://www.dyddtech.com).

Este repositorio distribuye el runtime empaquetado y cómo usarlo.

---

<div align="center">
  <sub><b>ESTELA</b> — hecho con ☄️ por <a href="https://www.dyddtech.com"><b>D&DD Tech</b></a> · Copyright © 2026 D&DD Inversiones</sub>
</div>
