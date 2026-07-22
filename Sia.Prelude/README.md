# Sia.Prelude Reference

Targets: `net10.0`, `net10.0-browser`.

| API | Reference | Contract |
|---|---|---|
| `ReactorBase`, `Sid<TId>` | [Common](Common.md) | Event-maintained addon base and observable key |
| `Mapper<TId>` | [Mapper](Mapper.md) | `TId -> Entity` |
| `Aggregator<TId>` | [Aggregator](Aggregator.md) | `TId -> aggregation entity` |
| `Hierarchy<TTag>` | [Hierarchy](Hierarchy.md) | Parent/child index and inherited enable state |
| `Sia.Reactive` | [Reactive](Reactive.md) | Reducer-driven ECS output graph |

## Shared Constraints

- Reactors and `Reconciler` are world addons.
- Dispatcher callbacks and internal collections are not synchronized.
- Mutate observed state through generated commands; direct `ref` writes do not
  update derived indexes.
- Cached matcher queries require a single disposal owner.
- Remove addons or dispose the world to detach listeners and owned queries.

```csharp
var mapper = world.AcquireAddon<Mapper<Guid>>();
var reconciler = world.AcquireAddon<Sia.Reactive.Reconciler>();
```
