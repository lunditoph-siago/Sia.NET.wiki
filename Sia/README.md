# Sia Core

Namespace: `Sia`. Serialization namespaces: `Sia.Serialization` and
`Sia.Serialization.Binary`.

## Modules

| Module | Reference |
|---|---|
| `Auxiliary` | [HLists, type unions, context, collections](Auxiliary.md) |
| `Buffers` | [Managed and unmanaged buffers](Buffers.md) |
| `Components` | [Offsets, delegates, bundles, template contracts](Components.md) |
| `Entities` | [Handles, hosts, matchers, queries, iteration](Entities.md) |
| `Events` | [Dispatch, queues, channels, histories](Events.md) |
| `Runners` | [Sequential and parallel execution](Runners.md) |
| `Serialization` | [World serialization](Serialization.md) |
| `Systems` | [Chains, stages, dependency planning, schedules](Systems.md) |
| `Worlds` | [World lifecycle, addons, commands, sub-worlds](Worlds.md) |

## Ownership Rules

- Dispose `World`, `SystemStage`, owned queries, runners, barriers, and native
  buffers deterministically.
- `World.Query(matcher)` caches by matcher; do not dispose a shared query.
- Do not structurally mutate a host while iterating it.
- Direct component-reference writes are silent.
- Serialize world/dispatcher mutation; component row writes may run in parallel
  only when rows and shared state are independent.
- Treat an invalid `Entity` as permanently invalid.
