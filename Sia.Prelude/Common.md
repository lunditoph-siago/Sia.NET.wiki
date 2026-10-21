# Common Reactor APIs

## Source Files

| Path | Scope |
|---|---|
| `Sia.Prelude/Reactors/Common/ReactorBase.cs` | Reactor lifecycle and subscriptions |
| `Sia.Prelude/Reactors/Common/QuerySubscription.cs` | Matcher-level host/entity add-remove watch |
| `Sia.Prelude/Reactors/Common/Components/Sid.cs` | Observable identifier component |

Namespace: `Sia.Reactors`.

## `ReactorBase`

`ReactorBase : IAddon` stores its owning `World`. Protected `Listen` overloads
support global, typed, void-returning, and target-specific listeners. Registered
unlisten operations run during `OnUninitialize`.

Derived lifecycle overrides must call the base implementation exactly once.

## `ReactorBase<TTypeUnion>`

The generic base watches `TTypeUnion` through a `QuerySubscription`, forwarding
changes to `OnEntityAdded`/`OnEntityRemoved`. Uninitialization detaches listeners
without disposing the world's cached query.

`World.Query` caches equal matchers. Do not dispose a shared query while another
consumer still needs it.

## `QuerySubscription`

`QuerySubscription(IReactiveEntityQuery query, EntityHandler onAdded,
EntityHandler onRemoved)` watches matching hosts and entities:

- Existing and newly added hosts replay their entities as adds.
- Creation, release and migration across the matcher boundary notify callbacks;
  migration between matching hosts does not.
- Host removal detaches listeners before reporting remaining valid entities as removed.
- `Dispose()` is idempotent: it detaches listeners without disposing the query
  or replaying removals. Query disposal remains the caller's responsibility.
- Failed construction attempts to detach listeners before rethrowing.
  Host removal attempts all cleanup/callbacks and aggregates failures.

`ReactorBase<TTypeUnion>`, `AggregatorBase<TId>` and
[`Hooks.UseQuery<TTypeUnion,TCapture>`](Reactive.md) share this watch behavior.

## `Sid<TId>`

```csharp
var entity = world.Create(HList.From(Sid.From(id)));
world.Execute(entity, new Sid<Guid>.SetValue(newId));
```

`SetValue` copies the old key to `Previous`, assigns `Value`, then dispatches the
command. Direct `ref` mutation leaves reactor indexes stale.

`entity.SetSid(id)` resolves its world from `entity.Host.World`; it throws if
the entity was never attached to a world. Prefer explicit `world.Execute` when
you already hold the world reference.

## Constraints

- Reactor callbacks execute synchronously on the mutating thread.
- Reactor collections are not synchronized.
- `Entity` equality remains stable across archetype migration.
- Stored destroyed entities are invalid and must be removed through lifecycle
  callbacks.
